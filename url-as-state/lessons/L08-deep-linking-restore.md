# Deep Linking and Restoring Application State
> A cold-loaded URL is a blueprint, not a snapshot — you rebuild the view from it, you don't wait for it to arrive.

**Tier:** 8/10 - Deep Linking and Restoring Application State | **Lesson handle:** `deep-linking-restore`

## Intuition

Every lesson so far has treated the URL as something your app *writes* — you click a tab, you call `pushState`, the address bar updates. Deep linking is the mirror image: someone else's browser lands on that URL with **no app state at all**. No component tree has mounted, no filter is "selected" in memory, nothing is "currently open." All that exists is the string in the address bar and whatever your server or bundler serves as the initial HTML/JS.

The mental model that breaks people here is treating the URL as a *resume point* — as if the app was running, got paused, and the URL just tells it where to un-pause. That's backwards. On a cold load there is no paused app to resume. There is only a URL and a blank slate. Your job is to **parse the URL and derive the entire view from scratch**, the same way you'd construct an object from a JSON payload rather than "restoring" it from thin air.

This is also the moment where all the sloppy assumptions from earlier in the app's life come due. If lesson 5 taught you to serialize state into the URL, and lesson 7 taught you to give every surface an address, lesson 8 is where you pay the bill: every one of those params can now arrive **missing, malformed, stale, or hostile**, because you no longer control how someone got here. They could've bookmarked it eight months ago before you renamed a filter. They could've hand-edited the query string. They could've followed a link from a Slack message someone typo'd. Deep linking isn't just "read the URL on load" — it's "read the URL on load *as if you don't trust it*."

## What's actually happening

There are two separable jobs bundled into "deep linking," and conflating them is where most implementations get muddy:

1. **Parsing** — turning the URL string into a typed, in-memory representation of intended state (which tab, which page, which filters, which item is selected).
2. **Realizing** — turning that intended state into an actual rendered view, which usually means firing off data fetches, since the URL only encodes *what* to show, not the data needed to show it.

A URL like `/projects/842/tasks?status=open&sort=due&page=2` doesn't contain a task list. It contains a **recipe** for one: "fetch project 842, fetch its tasks filtered to open status, sorted by due date, page 2." On every normal in-app navigation, most of that data is probably already sitting in memory or cache — you clicked from somewhere, so project 842 was already loaded. On a cold deep link, none of it is. You have to fetch the project *and* the task page *and* validate that project 842 even exists and that this viewer can see it, all before you can render anything but a loading state.

This is why deep linking is usually the point where teams discover their URL-sync logic was accidentally coupled to "the app is already running." A `useEffect` that reads `searchParams` and calls `setFilter` works fine for in-app changes but silently does nothing useful on first paint if the fetch that filter depends on was never triggered — you get an empty screen because the *filter* state synced but the *data* never got requested.

```mermaid
sequenceDiagram
    participant Browser
    participant Router as App Router / Parser
    participant Store as Component State
    participant API as Data Layer

    Browser->>Router: Cold load /projects/842/tasks?status=open&page=2
    Router->>Router: Parse & validate params (fallback invalid ones)
    Router->>Store: Set intended state (projectId=842, status=open, page=2)
    Store->>API: Fetch project 842
    Store->>API: Fetch tasks (status=open, page=2)
    API-->>Store: Project not found? Data returned?
    alt project missing or forbidden
        Store->>Browser: Render 404 / redirect
    else data returned
        Store->>Browser: Render full view matching URL
    end
```
**Takeaway: a deep link isn't rendered from the URL — it's rendered from data the URL tells you to go fetch, and every step between parse and paint can fail.**

### The three failure classes you must handle on every param

| Failure class | Example | What "handle it" means |
|---|---|---|
| **Missing** | No `?sort=` present at all | Apply a documented default (`sort=recent`), don't crash or show "undefined" |
| **Malformed** | `?page=banana` or `?status=<script>` | Coerce/validate against an allowlist or type; fall back to default on failure |
| **Stale / dangling reference** | `?project=842` but project 842 was deleted | Fetch, discover it's gone, show a real "not found" state — not a blank screen or infinite spinner |

Notice these are three genuinely different bugs with three different fixes. "Add a default" only solves the first one. Teams that only handle the missing case get a working feature demo and a broken feature in production the day a user bookmarks a page and the underlying record changes.

> **Common misconception:** "I already validate this state when the user picks it interactively (a `<select>` only offers valid options), so I don't need to validate it again on the URL." Interactive selection and URL parsing are different trust boundaries. The `<select>` constrains what your *own UI* can produce — it says nothing about what a hand-typed, bookmarked, shared, or eight-versions-old URL can contain. You must validate at the URL boundary independent of whether your UI would ever generate that value.

### Deriving vs. restoring

The word "restore" invites a subtly wrong mental model — that you're putting something back the way it was, like undo. What you're actually doing is **deriving** state fresh from a URL, the exact same derivation whether this is the first load of the session or the 40th. This matters because it means your "read URL → build state" function should be **one function**, called identically on cold load and on every subsequent URL change (back button, link click, programmatic navigation). If you write a special "restoreFromURL()" that only runs once on mount, and a separate "syncFromURL()" that runs on every change thereafter, you now have two implementations of the same logic that will drift — one of them will handle a param the other forgets, and the bug will only show up on whichever path you tested less.

```mermaid
flowchart TD
    A[URL changes: cold load, back/forward, or link] --> B{Run the SAME parse function}
    B --> C[Validate each param]
    C -->|valid| D[Use param value]
    C -->|missing| E[Use documented default]
    C -->|malformed| F[Use documented default + optionally warn/log]
    D --> G[Derived intended state]
    E --> G
    F --> G
    G --> H[Trigger fetches implied by state]
    H --> I{Data resolves?}
    I -->|found & authorized| J[Render view]
    I -->|not found / forbidden| K[Render explicit empty/error state]
```
**Takeaway: cold load and every later URL change should run through the identical parse-validate-derive path — a second, mount-only code path is where drift bugs hide.**

## The workflow (copy this)

1. **Write one `parseUrlState(url)` function that returns a fully-defaulted, typed object.** Every key gets a value — never `undefined` for a key your view logic checks. This function must not read component state, not read a store, not read anything but the URL itself (and maybe a static allowlist/config). Pure function in, typed object out.
2. **Validate every param against an explicit rule, not an implicit one.** For enums (tab, sort, status), check membership in an allowlist and fall back if absent. For numbers (page, id), parse and range-check (`page >= 1`, integer) and fall back on `NaN` or negative. For free text (search query), just cap length/sanitize for rendering — don't over-validate, since search text is supposed to be arbitrary.
3. **Call `parseUrlState` in exactly one place at the top of your routing/mount logic**, and feed its output into both (a) your rendered UI state and (b) whatever triggers data fetching. Don't let two different components independently re-parse the same URL with slightly different logic.
4. **Make the fetch layer aware that "derived state" ≠ "confirmed valid."** `projectId=842` parsed cleanly as a number — that only means it's a *well-formed* id, not a *real* one. The fetch can still 404. Treat that as a normal, expected branch, not an exception.
5. **Render three distinct states, not two: loading, error/not-found, and success.** A deep link's most common failure mode in the wild is a blank screen because only "loading" and "success" were built, and a dead link just hangs in loading forever waiting on a fetch that already resolved to 404.
6. **Re-run step 1-5 on every subsequent URL change**, not just on cold mount — wire it to your router's navigation events (or `popstate`) so back/forward and in-app links go through the same derivation, per lesson 6's single-source-of-truth principle.
7. **Decide and document your fallback behavior per param**, and put it somewhere a future engineer will find it (a comment block next to `parseUrlState`, or a small table in your README). "What happens if `sort` is garbage" should never require reading the whole function to answer.

## Produce the artifact

Take one screen in a real or practice app that currently only works when navigated to in-app (e.g., a filtered list reached by clicking a tab). Produce:

1. A `parseUrlState(searchParams)` function (in your framework of choice) that returns a fully-defaulted object for that screen, with an explicit validation rule per param, written as a short table (param → valid values → fallback).
2. A short paragraph naming what happens for each of the three failure classes (missing / malformed / stale reference) specifically for that screen's data — e.g., "if `itemId` parses as a number but no such item exists, render `<NotFound item='task' />`."
3. Verify it by hand: open the URL with (a) all params present and valid, (b) one param missing, (c) one param malformed, (d) a well-formed but nonexistent id. Confirm each produces the intended screen, not a crash or blank page. Paste the four URLs and what rendered next to each — that's your proof, not a claim that it "should work."

## Pitfalls

- **Treating "no params" as "no state to derive."** An empty query string still means something — it means *defaults*. If your parser only runs when params exist, a bookmarked bare URL renders differently than clicking "reset filters," which is the same bug lesson 1's paste test was designed to catch.
- **Only building the happy path in dev, where you always navigate in-app.** The deep-link code path is invisible in normal development because you rarely paste your own URLs into a fresh tab. It has to be tested by literally pasting URLs cold — dev habits will not exercise it.
- **Validating shape but not authorization.** `projectId=842` might be a real project — that a different user can't see. "Found in the database" and "allowed to view" are separate checks; conflating them either leaks data or shows a confusing generic error instead of the right one.
- **Two parsers instead of one.** A `getInitialState()` for mount and a `useEffect` for updates that don't share a code path will diverge the first time someone adds a new param and only updates one of them.
- **Fetching before validating.** Firing a request for `page=-1` or `page=Infinity` because you didn't range-check first wastes a round trip and can produce confusing backend errors that leak implementation details into your error UI.
- **Silently swapping in a default without telling anyone (including future-you).** If `sort=popularity` (a param you removed last quarter) silently falls back to `sort=recent`, a user who bookmarked the old URL gets a different view than they expect with zero signal that anything changed. Consider a one-time toast/banner for that case if the distinction matters to users, and definitely log it server-side so you can see how often dead links get hit.
- **Forgetting pagination/selection defaults must be *cheap* to compute.** If your fallback for a malformed `page` param requires knowing the total item count (to clamp to the last valid page), you've created a dependency loop between validating the URL and having already fetched data. Simpler: clamp obviously-invalid values (negative, non-numeric) to `1` up front, and let a legitimately-out-of-range-but-numeric page (`page=9999` on a 3-page list) just return an empty result set with a "no results" state — don't try to be clever and silently redirect.

## Terms used

- **Deep link** — a URL that points not just to an app, but to a specific state *inside* it, intended to be followed from a cold start (no prior app session).
- **Cold load** — the browser has no existing app state in memory; everything must be constructed fresh from the request (URL, and on SSR, the server request too).
- **Hydration** *(previewed here, covered in lesson 9)* — the process of an already-server-rendered page attaching interactivity in the browser; deep linking and hydration both care about "derive identically from the URL," which is why they're closely related.
- **Fallback value** — the value substituted when a URL param is missing or fails validation; should be an explicit, documented default, not an accidental `undefined`.
- **Trust boundary** — the line past which input must be treated as untrusted; the URL is always outside this line, regardless of whether your own UI happens to only ever produce valid values.
- **Dangling reference** — an id or slug that is well-formed and was once valid but no longer resolves to real data (deleted, moved, or permission-revoked).
- **Derivation function** — a pure function that maps URL → state, intended to be the single call site used by both cold load and subsequent navigation.

## Going deeper

- Read your router's documentation section on "loaders" or "data dependencies" if it has one (many modern routers — React Router's loaders, Remix's loaders/actions, Next.js's route handlers — exist specifically to formalize "URL implies a fetch" as a first-class concept rather than something you bolt on in a `useEffect`). Understanding why that pattern exists will make this lesson's workflow feel less like a manual chore and more like something your tooling can enforce for you.
- Look at how any URL-shortener-adjacent product (a bookmarking tool, a saved-search feature) handles dead links — that's deep linking's failure mode in the wild, and seeing real "this link no longer works" UX will sharpen your instinct for what a good not-found state looks like versus a lazy one.
- The next lesson (SSR, Hydration, and the URL as the Server's Only Input) extends this exact derivation function to the server: the same `parseUrlState` you write here becomes the thing your server-rendering code calls too, so keep it free of anything browser-only (`window`, `document`) if you think SSR is in your future — that constraint will make lesson 9 far less painful.

## Check yourself

1. Why is "restore state from the URL" a misleading phrase for what actually happens on a cold load?
2. Name the three failure classes every URL param must be handled for, and give an example of each that is *not* the missing-param case.
3. Why is it a bug (not just a style preference) to have a separate `restoreFromURL()` used only on mount and a `syncFromURL()` used only on updates?
4. A URL contains `?userId=55`, and 55 is a syntactically valid integer that parses fine — but the user was deleted last week. Which validation step does this fail, and at what layer should that failure be caught?
5. Why must a param's fallback/default be *documented*, not just implemented?

<details><summary>Answers</summary>

1. "Restore" implies there's a previous in-memory state being reinstated, like undo. On a cold load nothing was ever in memory — the state must be freshly *derived* from the URL string, identically to how it would be derived from any other URL, not "put back."
2. Missing (param absent — e.g., no `?sort=` at all), malformed (param present but invalid — e.g., `?page=abc`), and stale/dangling reference (param well-formed but points to data that no longer exists or isn't authorized — e.g., `?project=842` for a deleted project).
3. Because the two functions will inevitably drift as the app evolves — a new param added to one won't automatically get added to the other, producing a bug that only appears on cold load or only on later navigation, depending on which path was updated. One shared parse function guarantees both cases stay in sync by construction.
4. It passes shape/type validation (it's a well-formed integer) but fails existence/authorization validation. That check can only happen at the data-fetching layer, after the fetch resolves (or 404s/403s) — it cannot be caught by parsing the URL string alone.
5. Because an undocumented fallback is invisible to whoever debugs a "weird" bug report later — without a written record of "missing `sort` → defaults to `recent`," a future engineer (or you, in six months) has to re-derive the behavior by reading code, and a user who hits the fallback silently gets a different view than they expected with no way to know why.

</details>

## TL;DR

- A cold-loaded URL has no prior app state behind it — you must *derive* the full view from the URL string, not "resume" from it.
- Deep linking is two jobs: parsing the URL into typed intended state, then realizing that state by fetching the data it implies.
- Every param can arrive **missing**, **malformed**, or as a **stale/dangling reference** — these are three different bugs needing three different fixes; handling only "missing" is not enough.
- Write exactly one `parseUrlState` function, called identically on cold mount and every later navigation (back/forward, in-app links) — two separate implementations will drift.
- Validate before fetching: range-check and allowlist-check params before spending a round trip on obviously-invalid input.
- The URL is always outside your trust boundary, even for values your own UI would never produce — a bookmark, hand-edit, or shared link bypasses your UI entirely.
- Render three distinct states — loading, error/not-found, success — not two; a dead link with no "not found" state just hangs forever.
- Document every fallback default next to the parser; an undocumented fallback is a debugging trap for your future self.
- The parser you write here should stay browser-free (no `window`/`document`) if SSR is coming — lesson 9 reuses it directly.
