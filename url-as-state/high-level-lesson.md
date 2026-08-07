---
title: "URL as State — Every Screen a Pasteable Link: HIGH-LEVEL LESSON"
tags: [url-as-state, routing, state-management, frontend, ssr, study-guide, high-level-lesson]
---

# URL as State — Every Screen a Pasteable Link
### The Standalone Mini-Course

> Voice-Q&A note: this file is a complete, self-contained mini-course covering all ten rungs of the URL-as-State ladder. It assumes nothing from outside itself — every term is defined the first time it's used. Read it top to bottom once, then use it as the shared context for a spoken back-and-forth: ask "explain Part 4 again but slower," "quiz me on Part 7," "what's the difference between Part 5 and Part 10's view of query params," and the answers should already be sitting in here.

## Why this whole topic exists, in one paragraph

Most web apps keep the interesting state — which tab is open, which filters are on, how the list is sorted, which modal is showing, what page you're on — in memory: a `useState`, a class field, a store. That state is invisible to anyone but the current tab, and it evaporates on reload. Send a teammate a link and they land on the default view, not the one you were actually looking at. This course is about the opposite discipline: treating the **URL as the source of truth for view state**, so that every meaningful screen the user can reach has an address. There's one test that governs the entire climb, and you'll see it again and again: **the paste test** — copy the URL, open it in a brand-new tab, and see whether you land on the exact same view. If you do, the state was in the right place. If you don't, it wasn't. We start from *why* this matters at all and end at architecting a whole application where every screen — filtered, sorted, paginated, mid-wizard, server-rendered — is one pasteable, trustworthy link.

Ten parts. Each one builds on the last, but each is also explained fully in place, so you can jump around without losing the thread.

---

## Part 1 — Why the URL Is State

### The Handle
The URL is the one piece of state you can paste into a chat window. If a view can't survive being pasted, its state is in the wrong place.

### The mechanism, explained

Here's the reframe this whole course rests on: **a URL is not an address — it's a save file.** An address just tells you where a building is; it doesn't tell you what's happening inside it. A save file is different — it encodes a specific configuration: where your character is standing, what's in their inventory, what level you're on. That's what a good URL does for a web view. `https://shop.example.com/products?category=shoes&sort=price-asc&page=3` isn't just "the products page" — it's a complete, restorable description of *this exact filtered, sorted, third-page view*.

Why can a URL do this job when nothing else in the browser can? Because a URL is, mechanically, just a string. That sounds trivial, but it's the whole trick. Because it's a string, it can be copied, retyped by a human, pasted into Slack, saved as a bookmark, indexed by a search engine, and handed to a server as a GET request or to your JavaScript via `window.location`. Compare that to a value sitting in `useState` inside a React component: that value lives in RAM, tied to one running JavaScript instance in one browser tab. The instant that tab closes, the instance is garbage-collected and the value is gone — there is no way to "copy" it to someone else unless you first serialize it into something transportable, and the URL is the transport mechanism the entire web was built around. No backend database required, no localStorage, no cookies — just the decision, made by you the developer, to write the relevant piece of state into the address bar instead of leaving it stranded in memory.

This gives you a design question to run on *every* piece of UI state you're about to create, and it's a better question than "is this convenient to implement": **should this survive a copy-paste?** That's the paste test, precisely: if you select the current URL, copy it, and paste it into a fresh tab — or send it to a coworker on a different machine — should the resulting page look like what you're looking at right now? If yes, that state belongs in the URL. If no, or "it doesn't matter," it can stay in memory.

Run it on a few concrete cases to feel the shape of the answer. A submitted search query — "wireless mouse" — obviously passes: if you send someone the link, they should see mouse results, not an empty search box. Which tab is active on a settings page (Profile/Billing/Security) passes too: pasting the exact tab into a Slack thread beats "go to settings and click Billing yourself." Whether a dropdown menu is currently open clearly fails: that's a transient interaction artifact, and if the pasted link popped the dropdown open uninvited, that would be actively annoying — it stays in memory. The text currently sitting in a search box *before* you hit Enter — as opposed to the submitted query — arguably fails too: it's a draft, not a result, so it stays local and only gets promoted to the URL on submit (or on a debounce, which Part 6 covers in full). Some cases are genuinely ambiguous — scroll position in an infinite list, for instance, is sometimes worth restoring (a long article) and sometimes not (a live chat feed that should always open at the bottom). When the test gives an ambiguous answer, that's a cue to make a deliberate product decision, not to default silently either way.

Notice what the paste test is *not* asking. It isn't asking "is this state important" or "is this state complex to encode." It's asking one narrow, mechanical question: would a fresh render, given only this string and nothing else, look right? That narrowness is the whole value of the test — it's easy to talk yourself into "everything is state, everything matters" and cram implementation details into query params, and it's just as easy to swing the other way and leave genuinely shareable views trapped in memory because "it's just a filter, who cares." The paste test cuts through both failure modes because it never asks what state *is* — only what a stranger, holding nothing but the string, would see.

One thing to internalize now, because it's the seed of a problem the whole course circles back to (most sharply in Part 6): the moment you decide a piece of state belongs in the URL, the URL — not a `useState` variable — becomes its **one source of truth**. If you also keep a parallel copy in component state, you have two representations of the same fact, and they will eventually disagree: the URL says `page=3` but the table shows page 1 because a click handler updated local state and forgot to touch the address bar. "Belongs in the URL" should mean "the URL is the only place it truly lives" — anything else is a read of it, never a peer.

Taking this seriously buys you, for free, without bespoke code for each: **shareability** (every meaningful view becomes a link a teammate or support agent can send, killing a whole category of "can you screen-share so I can see what you're seeing" conversations), **bookmarkability** (a user can save a specific report configuration and return to it exactly as they left it), **correct back/forward** (if the URL changes every time the view meaningfully changes, the browser's native back button becomes a free undo stack — Part 4 covers the mechanics that make this work correctly rather than accidentally), **SSR and crawlability** (a server that receives a request can render the exact view the URL implies, and search engines can index individual filtered views instead of just a generic landing page — Part 9 goes deep here), and **reload survival** (a hard refresh doesn't dump the user back to a blank default, which alone eliminates a common source of rage-clicking).

One caution that belongs here, even though it's easy to overlook in a lesson about *maximizing* what goes in the URL: URLs are visible by default. They end up in browser history, server access logs, referrer headers, and screenshots. A value can pass the paste test — "yes, this should be restorable" — and still be unsafe to expose as plain text in an address bar. A session token is the canonical bad example: technically, putting it in the URL would let a pasted link "restore" a logged-in session, so a naive paste test seems to say yes. But the paste test is about view state a stranger should legitimately be able to *reproduce*, not about credentials that let them impersonate someone. The fix isn't to abandon the test — it's to redesign: put a non-sensitive lookup key in the URL and let the server resolve identity from it, rather than putting the sensitive value itself in the address bar.

### Worked example

You're building a project-management board. A user filters to "assigned to me," sorts by due date, and is looking at the third page of results. Run the paste test on each piece:

- `assignee=me` — paste test: yes. A teammate should see the same filtered set. → URL.
- `sort=due-asc` — paste test: yes, same reasoning. → URL.
- `page=3` — paste test: yes; pagination is part of "what you're looking at." → URL.
- "Is the filter panel currently expanded or collapsed" — paste test: no, that's a personal layout preference, not a shared view. → memory (or maybe user preferences storage, but not the URL).
- "Which row the mouse is currently hovering" — paste test: obviously no. → memory, and it shouldn't be "state" in any durable sense at all.

The resulting URL, `?assignee=me&sort=due-asc&page=3`, is a complete save file for the view. Paste it into a new tab and you should see exactly that board.

### Check yourself

1. Why is "the URL is a save file" a more useful mental model than "the URL is an address," and what does the save-file framing correctly predict that the address framing doesn't?
2. A teammate proposes putting the logged-in user's session token in the URL "so we can restore their session from a pasted link." What's wrong with this even though it seems to pass a naive paste test?
3. Once a value lives in the URL, why should component state for that value be a *read* of the URL rather than a second, independently-updated copy?

---

## Part 2 — Anatomy of a URL: Path, Query, and Hash

### The Handle
Origin = who and where, path = what, query = how you're viewing it, hash = where on the page. Four compartments, four jobs.

### The mechanism, explained

Before you can decide *where* in a URL a piece of state should live, you need to know the URL's compartments — its actual structural anatomy. Take a full address: `https://shop.example.com:443/products/shoes?color=red&size=10#reviews`. It breaks cleanly into four parts.

The **origin** is `https://shop.example.com:443` — the scheme (`https`), the host (`shop.example.com`), and the port (`443`, though it's usually omitted because it's the default for the scheme). The origin is the browser's security boundary: cookies, storage, and cross-origin request permissions are all scoped to it. For the purposes of this course, the origin answers "who and where" — which server is this request even going to.

The **pathname** is `/products/shoes` — a hierarchy of slash-separated **segments**. Conventionally, the path names *what resource you're looking at*. It reads like a folder hierarchy, and it's meant to be the canonical identity of the page: `/products/shoes` identifies a specific product page, the way a file path identifies a specific file. If you swap out `shoes` for `boots`, you're looking at a fundamentally different resource, not a filtered view of the same one.

The **query string** is `?color=red&size=10` — an unordered bag of key/value pairs, sometimes called "the search." Conventionally, the query carries *modifiers to the view named by the path* — filters, sort order, pagination — orthogonal knobs that tune how you're looking at a resource without changing which resource it is. `color=red&size=10` doesn't change which product you're on; it changes which variant or which subset of a listing you're seeing.

The **fragment**, or **hash**, is `#reviews`. Historically its job was to scroll the page to an element with that id — an in-page anchor. The hash has one property no other compartment shares: it is **never sent to the server**. A browser requesting `https://shop.example.com/products/shoes?color=red#reviews` sends only the path and query to the server; the hash is resolved entirely client-side, after the page has already loaded. That makes it uniquely suited to state the server never needs to know about, though in modern SPAs it's used less often now that the History API (Part 4) lets you change the path and query without a reload — the hash's old job of "change something without triggering navigation" isn't unique to it anymore.

The standard tool for reading and building the query string, so you never hand-parse `&` and `=` yourself, is `URLSearchParams`. Given a search string, `new URLSearchParams('color=red&size=10').get('color')` returns `'red'` directly — no splitting, no decoding by hand. You'll use this constantly starting in Part 3.

Knowing which compartment is conventionally *for* what is the seed of the design skill Part 5 formalizes fully: given a specific piece of state, do you put it in the path or the query? The short version, which Part 5 sharpens: path for things that identify the resource and are hierarchical (an org, then a project inside it, then an item inside that), query for things that are orthogonal modifiers with a sensible default (a filter, a sort, a page number). This part is just giving you the vocabulary so that distinction has somewhere to land.

### Worked example

`https://app.example.com/orgs/acme/dashboards/42?range=30d&compare=true#chart-2`

- Origin: `https://app.example.com` — which server, over which protocol.
- Path: `/orgs/acme/dashboards/42` — the org `acme`, the specific dashboard `42`. This identifies *which dashboard*, hierarchically.
- Query: `?range=30d&compare=true` — modifiers on how you're viewing that dashboard: a 30-day range, comparison mode on. Neither changes which dashboard you're on.
- Hash: `#chart-2` — scroll to the second chart on the page once it's loaded. The server never sees this part of the request.

### Check yourself

1. Which compartment of a URL is never transmitted to the server, and what does that make it uniquely (if now less commonly) suited for?
2. In `/products/shoes?color=red`, which part identifies *what resource* is being viewed, and which part *modifies the view* of that resource — and what's the general rule that tells them apart?
3. What does `URLSearchParams` give you over manually splitting a query string on `&` and `=`?

---

## Part 3 — Reading and Writing URL State by Hand

### The Handle
`URLSearchParams` is your read/write head for the query string; `encodeURIComponent` is the seatbelt. Touch `location.href =` and the page reloads out from under you.

### The mechanism, explained

Strip away the framework and router for a moment and work with what the browser gives you directly. `window.location` exposes the *live current URL* as a set of properties: `location.pathname` (just the path, e.g. `/products/shoes`), `location.search` (the query string including its leading `?`, e.g. `?color=red`), `location.hash` (the fragment including its leading `#`), and `location.href` (the entire URL as one string). These are your read primitives.

To *read* a specific filter value on page load, you parse the search string with `URLSearchParams`: `new URLSearchParams(location.search).get('sort')` hands you back whatever the `sort` param currently holds, or `null` if it isn't present. To *build* a new query string, you construct or mutate a `URLSearchParams` instance and call `.toString()` on it — `.set('sort', 'price-desc')` followed by `.toString()` gives you a properly formatted, properly encoded query string ready to attach to a URL.

Two traps show up immediately, and both matter enough to name explicitly.

**The encoding trap.** Any value you place into a URL has to be **percent-encoded** so that characters with structural meaning in a URL — spaces, `&`, `=`, `#`, and non-ASCII characters generally — don't corrupt the URL's own syntax. `encodeURIComponent('a&b')` produces `a%26b`; without that encoding, a literal `&` inside a value would be indistinguishable from the `&` that separates two different query parameters, and your URL would silently parse wrong. The good news: `URLSearchParams` encodes for you automatically whenever you use `.set()` and then `.toString()` — which is exactly why you should prefer building query strings through `URLSearchParams` rather than hand-concatenating strings like `` `?sort=${value}` ``. Hand concatenation is where encoding bugs live.

**The reload trap.** Assigning directly to `location.search`, `location.hash`, or `location.href` — for instance `location.search = '?sort=price-desc'` — triggers a **full-page navigation and reload**. That's exactly right when you genuinely want to navigate somewhere, like following a hard link to a different page. It's fatal when what you actually wanted was a filter toggle updating in place — the whole point of a modern app updating its own address bar is usually to change the URL *without* blowing away all the JavaScript state and re-fetching everything from scratch. Updating the URL without triggering a reload is not something `window.location` assignment can do — that's the specific job of the History API, which is the entire subject of Part 4.

This part is deliberately the "manual foundation" — every router library (React Router, Next.js's navigation, and so on) that you'll ever use is built as a convenience layer directly on top of `window.location`, `URLSearchParams`, and the History API. Understanding this layer means you can debug what a router is doing under the hood, and it means you're not helpless in the (rare, but real) cases where you need direct access.

### Worked example

Reading a filter on load, without a framework:

```js
// On page load, figure out the current sort order
const params = new URLSearchParams(location.search);
const currentSort = params.get('sort') ?? 'relevance'; // default if absent
```

Building a new URL for a "sort by price" click, correctly encoded, without touching `location.href` directly yet (that final step is Part 4's job):

```js
const params = new URLSearchParams(location.search);
params.set('sort', 'price: low to high'); // deliberately has a space and a colon
const newQueryString = params.toString();
// -> "sort=price%3A+low+to+high" (space becomes '+', colon becomes %3A)
```

Notice `URLSearchParams` handled the encoding without you calling `encodeURIComponent` yourself — that's the payoff of routing everything through it instead of string-templating a query by hand.

### Check yourself

1. What specifically goes wrong if you build a query string by concatenating `` `?sort=${value}` `` instead of using `URLSearchParams`, when `value` happens to contain an `&`?
2. Why does assigning to `location.href` reload the page, and why is that the wrong tool for "the user toggled a filter checkbox"?
3. `new URLSearchParams(location.search).get('missingParam')` — what does this return, and how should your reading code handle that return value?

---

## Part 4 — pushState vs. replaceState and the Back Button

### The Handle
`pushState` = a new footprint the back button can retrace; `replaceState` = wipe the current footprint and stamp a new one. One history entry per thing the user would want to *undo*.

### The mechanism, explained

The History API is how you change the address bar *without* triggering the reload that plain `location.href = ...` assignment causes. It gives you two functions, and the difference between them is the single most consequential design decision in this entire course for how the back button feels.

`history.pushState(stateObj, '', newUrl)` **adds a new entry** to the browser's history stack and updates the visible URL. The page does not reload — no network request happens, no component tree gets torn down — but the browser's back button will now step backward to whatever URL was current before this call. Think of it as: you took a new step, and the browser remembers where you were standing before you took it.

`history.replaceState(stateObj, '', newUrl)` **overwrites the current entry** instead of adding one. The URL changes exactly the same way visually, but no new back-stack entry is created — hitting back will skip straight over this change to whatever came before the *previous* entry. Think of it as: you're standing in the same spot, but you've relabeled it.

Neither call triggers a network request or fires a page navigation event. Both are purely edits to the browser's in-memory history list plus the visible address bar. The `stateObj` you pass to either function is a value the browser stores alongside that history entry and hands back to you later — most usefully when you need extra context beyond what's encodable in the URL string itself.

Here's the part that actually matters day to day: **choosing between them is back-button design**, and getting it wrong produces one of two bad experiences. If you always `replaceState`, the back button becomes useless — it never takes the user anywhere, because nothing was ever recorded as a "place they were." If you always `pushState`, the back button becomes a swamp — every trivial refinement (every keystroke of a live search box, every checkbox toggle) becomes its own history entry, and the user has to click back a dozen times to escape something that felt like one continuous action.

The rule of thumb: a change the user would expect to **undo** by pressing back deserves a `pushState`. Navigating to a genuinely different item (clicking into a different email in an inbox), opening a modal the user would naturally dismiss with the back button, advancing to the next step of a multi-step wizard — these are all "footsteps" the user took, and back should retrace them one at a time. A change that's a minor, continuous refinement of the *current* view should `replaceState` instead: every keystroke of a search-as-you-type box (you emphatically do not want twelve back-presses required to escape a search you were just typing into), toggling a single checkbox in a filter panel, normalizing a param's casing. These aren't places the user "went" — they're adjustments to where they already are.

One more mechanic ties this together: the **`popstate` event**. It fires on `window` specifically when the user (or your own script, via `history.back()`/`forward()`/`go()`) navigates through the history stack — that is, when the browser moves *backward or forward* through entries that already exist. Critically, and this becomes load-bearing in Part 6, **`popstate` does not fire when your own code calls `pushState` or `replaceState`** — those are you writing new state, not the browser restoring old state, so there's nothing for the browser to notify you about. When `popstate` does fire, it hands you back the `state` object you originally passed to `pushState`, and that's your cue to re-render the view to match whatever URL the browser just restored the address bar to.

### Worked example

An email client. Clicking a different email in the inbox list is a "footstep" — the user would expect back to return them to the inbox, or to the previously-open email:

```js
function openEmail(id) {
  history.pushState({ emailId: id }, '', `/inbox/${id}`);
  renderEmail(id);
}
```

Typing into the inbox's search-as-you-type box is a continuous refinement of the current view — you don't want each keystroke to be a separate back-stop:

```js
function onSearchInput(query) {
  const params = new URLSearchParams(location.search);
  params.set('q', query);
  history.replaceState(null, '', `?${params}`);
  renderResults(query);
}
```

If the user then hits the browser's back button after doing both, `popstate` fires once — for the pushed navigation into the email — and the handler re-renders whatever the restored URL says, without needing to know or care that a `replaceState`-driven search happened along the way (replace calls never created stack entries to step back through).

### Check yourself

1. Why doesn't calling `history.pushState()` yourself trigger a `popstate` event, and what would go wrong if it did?
2. A checkbox filter uses `pushState` on every toggle. A user toggles it on, then off, then on again, then clicks the browser back button once. What do they see, and why is this a poor back-button experience?
3. Give one example (not from this lesson) of a UI change that deserves `pushState` and one that deserves `replaceState`, and justify each using the "would the user expect back to undo this?" test.

---

## Part 5 — Serialization: Query Params vs. Path Segments

### The Handle
Path names the *thing*; query tunes the *view*. Readable flat keys until the state is too gnarly to read — then and only then, a blob.

### The mechanism, explained

Now the central design decision of the whole course: given a specific piece of state you've decided (via the paste test in Part 1) belongs in the URL, *which compartment does it go in, and how do you encode it?*

The heuristic from Part 2, sharpened into something you can actually apply: put state in the **path** when it identifies the resource itself, is naturally hierarchical, and is canonical — meaning there's essentially one right way to write it. `/orgs/acme/projects/42` is a path because "which org, which project" is the resource's identity, not a lens on top of some other resource. Put state in the **query** when it's an orthogonal modifier — something that can combine freely with other modifiers and that has a sensible default when absent. `?status=open&sort=due&page=3` on a project's task list is query because a filter is not a resource; it's a lens on one. You could apply `status=open` to any project's task list — it doesn't identify which project you're on, it just tunes what you see within it.

A useful gut-check: if two people could reasonably disagree about which query params are "on" right now but would never disagree about which *page* they're looking at, that's evidence the disagreement-prone stuff belongs in the query and the identity stuff belongs in the path.

Once you know the compartment, the next question is encoding — how do you represent non-string values as characters in a URL, since a URL is fundamentally just strings?

A **boolean** is cleanest represented as *presence* rather than as the literal string `"true"`/`"false"` — `?archived` (present = true, absent = false) or `?archived=1` if you want an explicit marker. The reason to avoid the naive `?archived=false` is that the string `"false"` is truthy in JavaScript — `Boolean("false")` is `true` — so a careless read (`if (params.get('archived'))`) silently does the wrong thing. Presence-based encoding sidesteps the whole class of bug.

An **array** has three common encodings, in increasing order of how much it costs you in readability. **Repeated keys** — `?tag=a&tag=b` — which `URLSearchParams.getAll('tag')` reads natively as `['a', 'b']`, is the most "native" to the query-string format itself. **Comma-joined** — `?tags=a,b` — is compact and stays readable even as the list grows, at the cost of needing your own split-and-trim on read (and needing to handle a value that itself contains a comma, which is rare but not impossible). A **JSON-plus-encoded blob** — something like `?filters=%7B%22tags%22%3A%5B%22a%22%2C%22b%22%5D%7D` — should be your last resort, reserved for state that's genuinely nested (an object with several keys, some of which are themselves arrays) where flat keys stop being expressible at all.

The general principle underneath all of this: **prefer flat, human-readable keys whenever the state is simple.** A readable URL is a debuggable one — you can eyeball `?status=open&sort=due` in a bug report and immediately know what's being tested. It's also a hand-editable one (a support engineer or a curious user can tweak it directly) and a trustworthy one (nothing hidden). Reach for an opaque base64/JSON blob only once the state is genuinely too complex for readability to survive anyway — a whole saved dashboard configuration, for instance, where there was never going to be a readable flat representation regardless.

Finally, decide on a **canonical form**. Two views that are logically identical should produce identical URLs — consistent key ordering, and *omitting* any param that's just sitting at its default value, so `?page=1` and no `page` param at all mean exactly the same thing and, ideally, get written out the same way. This matters for caching (a cache keyed on the full URL string needs equivalent views to produce the same key), for "is this the URL I already have" comparisons, and it's the same discipline Part 10 pushes to its logical conclusion.

### Worked example

A task-tracker list view: which org, which project (identity) — plus status filter, tag filter, sort, and page (view modifiers).

- Path: `/orgs/acme/projects/42` — hierarchical, canonical, identifies the resource.
- Query: `?status=open&tags=urgent,billing&sort=-due&page=2`
  - `status=open` — flat key, simple enum value.
  - `tags=urgent,billing` — comma-joined array; readable, and the tag set is small enough that this doesn't get unwieldy.
  - `sort=-due` — a flat key with a convention (`-` prefix means descending) rather than two separate params (`sortField=due&sortDir=desc`) — a legitimate compactness choice as long as it's documented.
  - `page=2` — present because it's not the default (`page=1`, per the canonicalization rule, would be omitted).

If this task tracker later grows a genuinely complex "saved view" feature — a nested filter tree with AND/OR groups, several levels deep — that's the point where you'd stop trying to force it into flat keys and reach for either a JSON blob param or, per Part 10, a saved-view id that points at server-stored state instead.

### Check yourself

1. Why is `?archived` (presence-based) a better encoding for a boolean than `?archived=false` when you need to represent "not archived"?
2. You're deciding whether `sortBy=price` belongs in the path or the query for a product listing page. Walk through the reasoning that lands on "query."
3. Name the three common array encodings in query strings, and state one tradeoff each.

---

## Part 6 — Syncing URL and Component State Without Loops

### The Handle
Don't marry two sources of truth — crown one. Let the URL rule and the component merely read it, and the infinite loop has nowhere to start.

### The mechanism, explained

The moment you try to keep a component's local state and the URL in sync with each other, you meet the signature bug of this entire topic: the **feedback loop**. Here's the shape it usually takes, built with the best of intentions. You have a filter checkbox. Clicking it updates a `useState`. A `useEffect` watches that state and, when it changes, pushes the new value into the URL. A *second* `useEffect` listens for `popstate` (the back/forward event from Part 4) and, when the URL changes that way, updates the state to match. Both effects look correct in isolation, and individually they are. But wire them together and walk through what happens on a back-button press:

1. The browser fires `popstate` — the URL has already changed, for free, as part of native history navigation.
2. Your second effect runs, calling `setState(newValue)`.
3. The component re-renders with the new state.
4. Your *first* effect sees "state changed" and — because it has no way of knowing *why* it changed, only that it did — dutifully pushes that same value back into the URL with `pushState`.
5. Now the history stack has a duplicate entry. The user's next back-press appears to do nothing, because it's undoing the duplicate you just created, not the navigation they actually wanted to undo.

Nobody wrote an obviously wrong line of code. Each effect is individually, locally correct. The loop exists purely because both effects react to a *symptom* — "the value changed" — instead of asking *who caused this change* and *what kind of change it is*. That distinction is the entire cure, in every form it takes below.

There's a quieter cousin of the same disease that doesn't even need duplicate history entries to hurt you: **over-eager writes**. If every single keystroke in a search box immediately writes to the URL, and the URL write immediately triggers a re-render that re-derives the input's value from the URL, you can get cursor-jumping or visible input lag on every character. Same root cause — a write-back happening more often, and more synchronously, than the UI can comfortably absorb — and it gets fixed with the same class of tool: a guard on the write.

The architectural fix, not a clever patch: **pick one owner, and make the other side reactive-only.** Concretely, there are two levels to this.

The strongest version: **eliminate the local state entirely.** If you can read straight from `URLSearchParams` (or your router's `useSearchParams`-equivalent hook) on every render, do exactly that — no `useState`, no sync, no possible loop, because you never made a second copy of the value to begin with. You cannot desync from something you never duplicated. This is the right answer for the majority of URL-owned state: filters, sort, page, active tab. A slight per-render parsing cost is a fair trade for structurally eliminating an entire bug category.

The weaker but sometimes necessary version, for cases where you genuinely need local state — a debounced text input being the classic example, where you want the input to feel instant while the URL write lags behind: make the **URL → state** direction a one-way derivation, never an effect that also fires the other way for the same value. Read the initial value from the URL once. Write local state as the user types, for the input's own responsiveness. Route the eventual write-back to the URL through **one explicit function**, called from the event handler — not from a `useEffect` watching "did state change." And before that function actually calls `pushState`/`replaceState`, have it check whether the new value **actually differs** from what the URL currently holds; if it's the same, skip the write entirely. This single equality guard kills the large majority of real-world loops, because most loop bugs are, concretely, "an effect re-firing with a value that's already there."

The last piece: **debounce high-frequency writes**, and use `replaceState` — not `pushState` — for the intermediate, in-between values while the user is still typing or dragging. Commit a `pushState` only at a meaningful boundary: on blur, when the debounce settles, on pressing Enter. This is a direct application of Part 4's push-vs-replace judgment: individual keystrokes aren't "footsteps" the user wants the back button to retrace one at a time; the *settled* value, once, is.

And keep the `popstate` handler itself pure — URL in, state out, full stop, never triggering a write back to the URL. Because `pushState`/`replaceState` never themselves fire `popstate` (Part 4), a `popstate` handler that only ever reads the URL and calls `setState` is safe *as long as that `setState` doesn't, in turn, trigger the write-back effect* — which is exactly what eliminating the local state, or routing writes through one guarded function instead of a symmetric pair of effects, prevents.

### Worked example

A guarded, single-function write-back for a sort param, safe to call from anywhere without risk of building the loop:

```js
function setSortInURL(newSort, { push = false } = {}) {
  const params = new URLSearchParams(location.search);
  if (params.get('sort') === newSort) return; // guard: no real change, skip
  params.set('sort', newSort);
  const url = `${location.pathname}?${params}`;
  if (push) history.pushState(null, '', url);
  else history.replaceState(null, '', url);
}
```

And a debounced text filter that keeps typing responsive while avoiding a history entry per keystroke:

```js
const debouncedSync = debounce((q) => setSortInURL(q, { push: false }), 300);

function onSearchChange(e) {
  setDraft(e.target.value);       // local state — instant, for the input's own value
  debouncedSync(e.target.value);  // URL write — delayed, replace not push
}
```

Notice there is exactly one function that ever calls `pushState`/`replaceState` for this piece of state, it's called only from event handlers (never from an effect watching for "state changed"), and it self-guards against writing a value the URL already has. That combination is what makes the loop structurally impossible rather than merely "unlikely today."

### Check yourself

1. Walk through, step by step, why a `useEffect` that writes state to the URL *and* a separate `useEffect` that writes URL changes back into state can create a duplicate-history-entry bug on a single back-button press.
2. Why does eliminating local `useState` entirely (reading straight from `URLSearchParams` every render) categorically prevent the sync loop, rather than just making it less likely?
3. Why should high-frequency writes during typing use `replaceState` instead of `pushState`, and what specifically breaks with the back button if you get this backwards?

---

## Part 7 — The Full Vocabulary of Screen State in the URL

### The Handle
Every knob, tab, page, and modal gets an address. Ask two questions per knob — *does Back undo it?* (push vs. replace) and *did I preserve the other knobs?* (merge, never clobber).

### The mechanism, explained

With the mechanics from Parts 3–6 solid, this part is about **coverage** — systematically auditing every interactive surface on a screen and giving each one an address, rather than addressing state ad hoc as you happen to think of it.

The working vocabulary, the recurring cast of "kinds of screen state" you'll meet across almost any real app: the **active tab** on a page with multiple panels (`?tab=activity`), **sort order** on a list or table (`?sort=-created`), **pagination** — either page-number style (`?page=3`) or cursor style for infinite/streaming lists (`?cursor=abc123`), the **selected or open item** — often expressed as a path segment when it's the primary focus of the screen (`/inbox/msg-88`) or as a param when it's secondary, **expanded or collapsed rows** in a tree or accordion, an open **drawer or side panel**, and the current **step of a multi-step wizard**.

The one surface people leave out of the URL most often — and the one worth calling out specifically — is **modals**. It's easy to treat a modal as pure transient UI, but a modal is a view state exactly like any other: if a user opens an "edit user" dialog and wants to send a teammate straight to it, that's a legitimate deep link, not an edge case. There are two reasonable ways to address a modal. **Modal-as-route**: give it its own path, like `/users/42/edit` — the better choice when the modal has substantial, canonical content of its own (it's really a whole separate view rendered in an overlay). **Modal-as-param**: `?modal=edit-user&id=42` on top of whatever page you were already on — lighter-weight, and a better fit for modals that are genuinely ephemeral overlays on a page you don't want to "leave" conceptually. Either way, the contract is the same: a shared link should open straight into the modal already showing, and pressing the browser's back button should close the modal and return to the page underneath — not navigate away from the whole app.

Auditing a screen's surfaces this way forces two judgment calls per knob, and both of them draw directly on tools you already have from earlier parts.

**Push or replace?** — straight from Part 4. Opening a modal is a footstep; the user expects back to close it, so `pushState`. Switching to a genuinely different selected item — a different email, a different record — is also a footstep, `pushState`. Advancing a wizard step is a footstep, `pushState`. Re-sorting a table, changing the page number, or refining a filter, by contrast, are usually continuous refinements of the *same* view rather than places the user "went," so they're `replaceState` — you don't want the user to have to click back through every sort order they tried just to leave the list entirely.

**One slice or many, and how do they compose?** A real screen typically has *several* of these knobs coexisting in the query string at once — a tab, a sort, a page, maybe an open drawer, all simultaneously. That means every single writer of the URL must **merge into the existing query params, never clobber them wholesale**. If toggling the sort order wipes out the active filters because your sort-writing code rebuilds the query string from scratch instead of starting from the current one, you've broken every other slice of state on the page for the sake of writing one. The pattern that avoids this: always start from `new URLSearchParams(location.search)` — the *current* state — mutate only the one key you actually own, and re-serialize the whole thing. Never construct a brand-new `URLSearchParams()` from nothing when other params might already be present.

The standard this whole part is holding you to, stated plainly: there should be no meaningful screen a user can reach through clicking around your app that they cannot *also* reach by pasting a single link. If you can get there by clicking, you should be able to get there by pasting.

### Worked example

A support-ticket dashboard with a tab bar (open/closed/all), a sortable table, pagination, and an "assign ticket" modal. A user filters to the "open" tab, sorts by priority descending, is on page 2, and opens the assign-modal for ticket 501.

```
/tickets?tab=open&sort=-priority&page=2&modal=assign&ticketId=501
```

Each writer merges rather than clobbers:

```js
function openAssignModal(ticketId) {
  const params = new URLSearchParams(location.search); // start from CURRENT params
  params.set('modal', 'assign');
  params.set('ticketId', ticketId);
  history.pushState(null, '', `?${params}`); // footstep: back should close the modal
}

function changeSort(field) {
  const params = new URLSearchParams(location.search); // preserves tab, page, any open modal
  params.set('sort', field);
  history.replaceState(null, '', `?${params}`); // refinement, not a footstep
}
```

Because `changeSort` starts from the live current params and only touches `sort`, sorting the table while the assign-modal happens to be open doesn't silently close the modal or lose the active tab — every slice survives every other slice's writes.

### Check yourself

1. Why does opening a modal typically deserve `pushState` while changing the page number typically deserves `replaceState` — what's the underlying test that decides each?
2. What goes wrong if a "change sort" handler builds its new query string with `new URLSearchParams()` (starting empty) instead of `new URLSearchParams(location.search)` (starting from the current params)?
3. Give the two common ways to address a modal in a URL, and name one situation where you'd pick each.

---

## Part 8 — Deep Linking and Restoring Application State

### The Handle
A pasted link is a set of instructions to a stranger's browser. Read the whole view out of it, fetch what it implies, and default-or-fallback everything that's missing or garbage.

### The mechanism, explained

Everything so far has been about *writing* good URLs as the user interacts with a live app. This part is the other half of the contract: faithfully rebuilding a view from a URL that arrives **cold** — pasted by someone who's never used your app, restored from a bookmark six months old, opened for the first time on a different device. That restore path is what **deep linking** means.

The thing that makes cold loads categorically different from everything in Parts 3–7 is that on a cold load, there is **no prior in-memory state to lean on**. You can't ask "what was the component already showing" because nothing was already showing anything — this is the very first render. You have exactly one input: the URL string itself. The job is to read the *entire* view specification out of that string and then **act on it**: fetch whatever item the path names, apply whatever filters the query encodes, open whatever modal a param requests, jump straight to whatever page of results was specified — all before or during the first paint, not as an afterthought once some default view has already flashed on screen.

Because URLs are edited by hand, get truncated when pasted into chat apps with aggressive link-shortening, and routinely outlive the data they point to, robust restore has to survive genuinely imperfect input as a matter of course, not as a rare exception. Every param needs a **default** for the case where it's simply absent (`?page` missing → assume page 1) and, separately, a **fallback** for the case where it's present but doesn't make sense (`?sort=banana` → fall back to whatever the default sort is, rather than crashing or rendering nothing). A path segment naming a record that's since been deleted — `/tickets/9981` where 9981 no longer exists — should land the user on a clean, legible "not found" state, not a blank white screen or a console error they'll never see.

When several state slices need to restore *together* — imagine a filtered, sorted, paginated list, with one row expanded and a drawer open, all specified in a single cold-loaded URL — they need to compose without racing each other: the filter fetch and the "which row is expanded" logic shouldn't step on each other's loading states. And because restoring often means kicking off network requests the moment the page loads (fetching the specific item, the specific filtered page of results), the UI needs honest, visible **loading and empty states** for the window of time between "we parsed the URL" and "we have the data the URL implies." A view that just sits blank while data is in flight, with no loading indicator, reads as broken even though it's actually working correctly — just not communicating that it is.

Done well, a link becomes a durable, self-contained description of a view that *any* client can honor — not just the specific browser tab that originally produced it. That portability is the entire payoff of everything built in Parts 1 through 7: state that only lived in memory could never survive a cold load in the first place, so this part is really just cashing in on discipline you've already built.

### Worked example

A support dashboard receives a cold load at:

```
/tickets?tab=closed&sort=-priority&page=4&modal=assign&ticketId=9981
```

The restore sequence:

1. Parse every param up front: `tab='closed'`, `sort='-priority'`, `page=4`, `modal='assign'`, `ticketId='9981'`.
2. Validate each against what's legal (Part 10 formalizes this fully) — `tab` is one of a known set, `page` is a positive integer, `sort` matches a known field, `ticketId` at least looks like a plausible id shape.
3. Fetch what the *filters* imply: the closed tickets, sorted by priority descending, page 4 of results. Show a loading skeleton for the table while this is in flight.
4. Separately, fetch what the *modal param* implies: ticket 9981's full detail, needed to populate the assign-modal.
5. If ticket 9981 turns out to have been deleted since this link was shared, render the assign-modal's content as a clear "this ticket no longer exists" state — don't silently drop the `modal` param and pretend nothing was requested, and don't crash the whole page over one missing record while the table underneath is perfectly fine.
6. If `page=4` turns out to be past the end of the actual result set (maybe tickets were closed since the link was made and there are now only 2 pages), fall back to the last valid page rather than showing an empty table with no explanation.

### Check yourself

1. Why is "no prior in-memory state" the defining constraint of a cold load, and what does that constraint force you to do differently than when handling a click inside an already-running app?
2. A pasted link points at `/items/501` and item 501 has since been deleted. What's the correct restore behavior, and what's the wrong one this part explicitly warns against?
3. Why does restoring multiple state slices from one cold-loaded URL (filters + an open modal, say) require attention to loading/empty states in a way that a single already-running app interaction usually doesn't?

---

## Part 9 — SSR, Hydration, and the URL as the Server's Only Input

### The Handle
On the server the URL is *all you get* — so derive the first render from it on both server and client, identically, or hydration tears.

### The mechanism, explained

Server-side rendering (SSR) takes the URL's primacy from Part 1 and makes it *literal*, not just a design philosophy. On a server handling an incoming request, there is no `window` object, no browser memory, no prior click history — **the incoming request URL is the entire input the server has to work with.** Whatever the very first HTML the server sends back needs to represent, it must be derivable purely from the path and query of that one request.

Modern frameworks build this expectation directly into their APIs. Next.js hands a route component its `params` (path segments) and `searchParams` (query params) as arguments — there's no other channel for that first render to receive input. Remix and React Router run a **loader** function that receives the request (URL included) and is expected to fetch whatever data the view needs *before* rendering begins, so the HTML that goes out the door is already correct rather than a placeholder waiting to be filled in client-side. Because, by this point in the course, your view state already lives in the URL — filters, sort, page, all of it, per Parts 5 through 8 — SSR becomes almost free: the server reads the exact same params the client would have read, and produces the correct first paint on the first try, filters and sort and pagination all correctly applied, with no separate "server mode" logic to maintain.

The sharp edge here, and the reason this part earns its "Expert" placement in the ladder, is **hydration**. The server renders HTML from the URL and sends it down. The browser receives that HTML and paints it immediately — that's the fast initial paint SSR is prized for. Then the client-side JavaScript boots up and has to reconcile itself with that already-painted HTML, attaching event listeners and taking over interactivity, in a process called hydration. For hydration to succeed silently, the client's *own* first render — computed independently, using only what it has available — must produce output **identical** to what the server already rendered. If the client derives its initial state even slightly differently from how the server did — reads a URL param with a different default value than the server used, consults `localStorage` (which the server has no access to and therefore couldn't have accounted for), or uses something like `Date.now()` that's different by definition between the moment the server rendered and the moment the client boots — the two renders disagree. React (and most frameworks with a similar model) detects this as a **hydration mismatch**, and the practical consequence ranges from a console warning to the client silently discarding the server's HTML and re-rendering from scratch, throwing away the performance benefit SSR existed to provide in the first place.

The discipline that prevents this is the exact same single-source-of-truth principle from Part 6, just applied across a server/client boundary instead of across two pieces of client-side code: **derive the initial state purely from the URL, identically, on both sides.** No sneaking in `localStorage`, no client-only defaults that differ from the server's defaults, no timestamps computed at render time. If both server and client are asking the same question — "what does this URL say the initial state is?" — of the same input, they will, by construction, agree.

Two further payoffs fall directly out of taking URL-as-state seriously once SSR is in the picture, worth naming because they're easy to undersell. **Canonical URLs** — one clean, consistent address per logical view, which Part 10 formalizes — make pages properly indexable and de-duplicated by search engines and crawlers, since a crawler treats two different URLs as two different pages even if a human would consider them "the same view." And server/CDN **caching keyed on the full URL** works cleanly precisely *because* the URL fully determines the response: if the URL is a complete, deterministic description of the view (which is the entire thesis of this course), then caching by URL is caching by "logical view," which is exactly what you want.

### Worked example

A Next.js-style products page rendering `?category=shoes&sort=price-asc&page=2`:

```js
// Server-side (a route/page component receiving the request)
export default async function ProductsPage({ searchParams }) {
  const category = searchParams.category ?? 'all';       // same default as client
  const sort = VALID_SORTS.has(searchParams.sort) ? searchParams.sort : 'relevance'; // same validation as client
  const page = Number(searchParams.page) || 1;            // same fallback as client
  const products = await fetchProducts({ category, sort, page }); // resolved before HTML is sent
  return <ProductGrid products={products} initialCategory={category} initialSort={sort} initialPage={page} />;
}
```

The client component that hydrates on top of this must compute `category`, `sort`, and `page` using **the exact same default and fallback logic** — ideally by literally sharing the same `parseCategory`/`parseSort`/`parsePage` functions the server used, rather than reimplementing similar-but-not-identical logic client-side. That sharing is what guarantees agreement rather than merely hoping for it.

### Check yourself

1. Why does a server rendering from a request URL have no fallback source of state to lean on, unlike client-side code which always has "whatever was already in memory"?
2. What specifically causes a hydration mismatch, and why does using `localStorage` to compute a component's *initial* rendered state on the client risk causing one?
3. Why does caching a page by its full URL only work cleanly if the URL is a complete, deterministic description of the view — what would break if two logically different views could share one URL?

---

## Part 10 — Robustness, Validation, and URL-State Architecture

### The Handle
The URL is a public API strangers will fuzz — validate it like one, version it like one, canonicalize it like one. When the plumbing outgrows hand-rolled params, buy the typed library and design every screen to be one pasteable, trustworthy link.

### The mechanism, explained

Every part up to now has taught you to *write* good URLs. This final part is about what happens once your app has existed for more than a day and URLs stop being something only your own code produces, freshly, five seconds ago — and become something the entire world can produce *at* your app, at any time, in any shape. A user bookmarked a URL two years ago, before you renamed a query param. A user hand-edited `?page=3` into `?page=99999` out of curiosity. A user pasted a link from a chat app that truncated it mid-paste. A crawler is requesting nonsense query strings because crawlers request everything. None of this is a rare edge case — it's the *default* population of inbound traffic once a URL has circulated for any length of time. A form field only ever receives what your own `<input>` produced. A URL has no such luxury: it's an endpoint anyone can hit with any string, indefinitely, forever. The mental shift this part asks for: stop thinking of the URL as "the thing I write to sync my UI" and start thinking of it as **the thing strangers write to invoke my UI** — architecturally, a public API, deserving every discipline you'd apply to one: validation, defaults, versioning, canonicalization, and length limits.

**Validation** is the gate between "a raw string that arrived in `location.search`" and "a typed value the rest of your components are allowed to trust." `?page=abc`, `?sort=xyz` where only `price|name|date` are legal, an absurdly long string where a short id was expected — all of these are syntactically present but semantically wrong, and validation is what catches them before they reach a component that assumes they're already clean.

**Defaulting and fallback** handle the case where a param is simply absent, or present but failed validation. The critical design choice here: those two cases — missing, and invalid — should almost always route to **the exact same fallback**, indistinguishable from the component's point of view. If a missing `sort` quietly shows the default sort but an invalid `sort` shows an error banner, you've punished the person who mistyped a URL more harshly than the person who never specified one at all, for no real difference in how "wrong" their input actually was. Both are the same event from the user's seat: "I ended up here without providing a valid value for this," whether that's an old bookmark or a hand-typed guess.

**Canonicalization** deals with the fact that multiple URLs can describe the exact same logical screen state — `?tags=a,b` versus `?tags=b,a` describe the same set; `?page=1` versus no `page` param at all mean the same thing. Canonicalization means picking one preferred representative form and steering everything toward it — omit params that equal their default, sort compound values into a consistent order — so that caches, SEO tooling, and any "is this the URL I already have" comparison in your own code all agree on one true form per view.

**Versioning** acknowledges that your serialization format will change as the app evolves, and old links, saved months or years ago, need to keep resolving to *something reasonable* even after the format that originally produced them no longer exists anywhere in your current codebase. For simple flat query params, this often just means your reading code tolerates old key names alongside new ones. For anything you JSON-encode into a single opaque param — a saved filter tree, a wizard's in-progress draft — it's worth an explicit version tag baked into the payload itself, so your decoder can branch cleanly: `if (data.v === 1) return migrateV1(data)`.

**Length and shape limits** exist because query strings and paths aren't infinite — browsers, proxies, and servers all impose practical ceilings (a commonly cited rough target is keeping full URLs under roughly 2000 characters for broad compatibility, though the real ceiling varies by your specific stack and is worth actually verifying rather than assuming). If a screen's state can grow unboundedly — a multi-select with hundreds of possible items, a deeply nested filter tree — the URL is the wrong home for the *overflow*, even if it's the right home for the common, small case.

The property that ties validation and defaulting together at the code level is that every URL-parsing function must be **total**: defined, and non-throwing, for *every* possible input in its domain, including empty strings, wildly malformed input, and absurdly long strings. `Number('abc')` silently producing `NaN`, which then poisons downstream arithmetic (`page * pageSize` becomes `NaN`, which becomes "zero results" or a broken infinite-scroll loop) unless you explicitly guard with `Number.isInteger` before trusting it, is the canonical example of what a non-total parser costs you. A parser that can throw turns an old, perfectly benign bookmark into a white screen.

The architectural payoff, and the capstone of this entire course: build **one validate-then-default-then-canonicalize seam per screen** — a `stateFromURL` function that's the single place raw `URLSearchParams` gets read and turned into trusted, typed app state, and its inverse `urlFromState` that serializes back out in canonical form. Nothing else in the app touches `URLSearchParams` directly; everything downstream trusts the seam completely, the same discipline as validating a request body once at an API boundary instead of scattering `req.body.foo` reads through business logic. Once your param count and complexity outgrow hand-rolled `URLSearchParams` plumbing, a typed library built for exactly this (nuqs and its peers, in the React ecosystem) earns its keep — type-safe parsers and serializers, debounced writes, push/replace control, all without re-deriving Part 6's loop guards from scratch every time. The whole ladder, standing up at once, is an app architected so that **every meaningful screen** — filtered, sorted, paginated, a modal mid-open, a wizard mid-step, server-rendered on first load, back-button-correct on every subsequent click — is a single URL you can validate like an API, cache like a resource, share like a note, and paste like a save file.

### Worked example

A total, validated parser for a product-listing screen's three params, following the pattern all the way through:

```js
const PAGE_DEFAULT = 1;
const SORT_DEFAULT = 'relevance';
const VALID_SORTS = new Set(['relevance', 'price-asc', 'price-desc', 'newest']);

function parsePage(raw) {
  const n = Number(raw);
  if (!Number.isInteger(n) || n < 1 || n > 500) return PAGE_DEFAULT; // never throws, never NaN
  return n;
}
function parseSort(raw) {
  return VALID_SORTS.has(raw) ? raw : SORT_DEFAULT; // invalid collapses to default, same as missing
}
function parseTags(raw) {
  if (!raw) return [];
  return [...new Set(raw.split(',').map(t => t.trim()).filter(Boolean))].slice(0, 20).sort(); // capped, deduped, canonical order
}

function stateFromURL(search) {
  const p = new URLSearchParams(search);
  return { page: parsePage(p.get('page')), sort: parseSort(p.get('sort')), tags: parseTags(p.get('tags')) };
}

function urlFromState(state) {
  const p = new URLSearchParams();
  if (state.page !== PAGE_DEFAULT) p.set('page', String(state.page));   // omit defaults -> canonical
  if (state.sort !== SORT_DEFAULT) p.set('sort', state.sort);
  if (state.tags.length) p.set('tags', [...state.tags].sort().join(',')); // sorted -> canonical
  const qs = p.toString();
  return qs ? `?${qs}` : '';
}
```

`urlFromState(stateFromURL(anything))` is idempotent — feed it a two-year-old bookmark with redundant defaults and out-of-order tags, and it either returns exactly what you'd expect, or a strictly more canonical version of it, never something different-but-equivalent. That's the whole architecture, in miniature.

### Check yourself

1. Why should "param is missing" and "param is present but invalid" almost always be handled by routing to the identical fallback, rather than treating the invalid case as more severe?
2. What does it mean for a URL parser to be "total," and why does a URL parser need this property in a way that a typical form's `onChange` handler doesn't?
3. If you version-bump a serialized state format from v1 to v2 and then delete the v1 parsing/migration code from your normalizer, what specifically breaks, and why is that failure invisible to the affected users?

---

## Closing thread

Walk back over the ten parts and notice they're really one idea, applied at increasing scope. Part 1 says: some state deserves to survive a paste. Part 2 gives that state somewhere to live. Parts 3 and 4 give you the mechanical tools to put it there without breaking the reload or the back button. Part 5 teaches you to choose the right compartment and encoding. Part 6 is the load-bearing discipline that keeps two representations of the same fact from fighting each other. Part 7 scales that discipline across an entire screen's worth of simultaneous knobs. Part 8 proves it works cold, for a stranger, with nothing but the string. Part 9 proves it works before your JavaScript has even booted. And Part 10 accepts that once it works, the world will throw everything it has at that string — and builds the seam that survives it. Every rung is the same question, asked at a bigger and bigger radius: *if all someone had was this URL, would they see exactly what you saw?*
