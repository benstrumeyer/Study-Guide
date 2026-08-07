# Why the URL Is State
> The URL is not a label for your app's location - it's a serializable snapshot of what the user is looking at, and the paste test tells you what belongs in it.

**Tier:** 1/10 - Why the URL Is State | **Lesson handle:** `why-url-is-state`

## Intuition

Open a product listing page, filter to "in stock," sort by price, flip to page 3, and copy the URL into a new tab. Does the new tab show the same filtered, sorted, paginated view - or does it dump you back at page 1 with no filters, forcing you to redo everything by hand?

That single question is the entire subject of this guide. Most web apps fail it constantly, and most developers have never noticed, because the failure is invisible from inside a single session. You never paste your own URL into a new tab mid-task - you just keep clicking. The failure only shows up when someone else tries to use the link you sent them, or when you try to bookmark a view and come back to it tomorrow, or when you hit the back button expecting to undo one step and instead lose your entire session.

Here's the reframe this lesson asks you to make: **a URL is not an address, it's a save file.** Every other piece of client state - a variable in memory, a value in `useState`, an entry in Redux - dies the instant the tab closes or reloads. The URL is the one piece of state that survives a refresh, travels through a Slack message, gets bookmarked, gets indexed by a search engine, and gets restored perfectly by the back button. If a piece of view state isn't in the URL, it isn't really "state" in any durable sense - it's scratch memory that evaporates the moment the page forgets it.

Once you see the URL this way, a design question falls out naturally for every piece of UI state you create: **should this survive a copy-paste?** That question - not "is this convenient to implement" - is what should decide whether something lives in the URL or in a `useState` call.

## What's actually happening

To understand why the URL can do this job at all, it helps to know what the URL actually *is* to the browser and the server, mechanically.

A URL is a string. That's the whole trick. `https://shop.example.com/products?category=shoes&sort=price-asc&page=3` is nothing more than a piece of text that a browser can hand to a server (as a GET request) or hand to your JavaScript (via `window.location` or the History API) to reconstruct a view. Because it's just a string:

- It can be copied, pasted, and retyped by a human.
- It can be stored - in a bookmark, in browser history, in a chat log, in a spreadsheet of "important links."
- It can be indexed by a search engine, which means *your specific filtered view* can show up in someone's search results, not just your homepage.
- It can be reconstructed from scratch by any client that understands the string format - a browser, a curl command, a server doing SSR, a different browser on a different machine.

Compare that to `this.state` in a React component. That state lives in RAM, tied to one running JavaScript instance in one tab. The instant that tab closes, the instance is garbage collected and the state is gone forever. There's no way to "copy" a `useState` value to another person unless you first serialize it into something transportable - and the URL is the transport mechanism the web was built around.

This is why the URL is often called the browser's most primitive - and most powerful - persistence layer. It requires no backend database, no localStorage, no cookies. It just requires that you, the developer, choose to write the relevant state into the address bar instead of leaving it stranded in memory.

```mermaid
flowchart TD
    A["User changes a view:<br/>filters a table, opens a tab,<br/>flips a page, applies a sort"] --> B{"Does this state<br/>change what's rendered<br/>in a way another visit<br/>should reproduce?"}
    B -->|Yes| C["Write it into the URL<br/>(query param or path segment)"]
    B -->|No| D["Keep it in memory<br/>(component state)"]
    C --> E["Paste test: open URL in<br/>a fresh tab -> same view renders"]
    D --> F["Fresh tab renders a<br/>default - and that's correct,<br/>because this state was never<br/>meant to survive"]
```
**Every state change forks into two buckets - "belongs in the address bar" or "belongs in RAM" - and the fork point is a single yes/no question about reproducibility.**

### The paste test, precisely

The mental tool this lesson hands you is called **the paste test**. It's deliberately simple so you can run it in your head in about two seconds for any piece of state:

> If I select this URL, copy it, and paste it into a fresh browser tab (or send it to a coworker on a different machine), should the resulting page look like what I'm looking at right now?

If the answer is yes, that state belongs in the URL. If the answer is no - or "it doesn't matter" - it can stay in memory.

Run the test on a few concrete examples:

- **A search query in a search box.** Paste test: yes, obviously - if you search "wireless mouse" and send someone the link, they should see mouse results, not an empty search box. This belongs in the URL.
- **Which tab is active on a settings page** (Profile / Billing / Security). Paste test: yes - if you're troubleshooting a billing issue with a teammate over Slack, "here's the exact tab, look at this" is far more useful than "go to settings and click Billing yourself." Belongs in the URL.
- **Whether a dropdown menu is currently open.** Paste test: no - a dropdown being open is a transient interaction artifact, not a "view" anyone would want restored. If you paste the link and the dropdown pops open uninvited, that's actively annoying. Stays in memory.
- **The text currently typed into a search box before you hit Enter** (as opposed to the submitted query). Paste test: arguably no - it's a draft, not a result. Most apps correctly leave in-progress typing in memory and only commit to the URL on submit or on a debounce. (Lesson 6 covers the debounce mechanics for this.)
- **Form validation error messages.** Paste test: no - these are ephemeral feedback tied to a specific submission attempt, not part of "the view" in any durable sense. Stays in memory.
- **Scroll position within an infinite list.** This one is genuinely debatable and depends on the app - sometimes yes (a long article you want to resume), sometimes no (a chat feed that should always open at the bottom). When the paste test gives an ambiguous answer, that's a signal to make a deliberate product decision rather than defaulting either way.

Notice the pattern: the paste test isn't asking "is this state important" or "is this state complex." It's asking one narrow, mechanical question - would a fresh render, given only this string, look right? That narrowness is what makes it reliable. It's easy to talk yourself into "everything is state, everything matters" and end up cramming implementation details into query params, or to swing the other way and leave meaningfully shareable views trapped in memory because "it's just a filter, who cares." The paste test cuts through both failure modes because it doesn't ask what state *is*, it asks what a *stranger with only the string* would see.

> **Common misconception:** "State that lives in the URL and state that lives in component memory are two separate concerns I can mix and match freely." In practice they are two representations of the *same* underlying data, and treating them as independent is exactly how you end up with the URL and the UI disagreeing - the URL says `page=3` but the table is showing page 1 because a click handler updated local state and forgot to update the address bar. The moment you decide a piece of state belongs in the URL, the URL - not a `useState` variable - becomes its one source of truth. Component state, if it exists for that value at all, should be a read of the URL, not a parallel copy of it. (This is the seed of the sync problem Lesson 6 solves in full; for now, just internalize that "belongs in the URL" means "the URL is the only place it truly lives.")

### What you gain when you take this seriously

Treating the URL as a first-class state container - rather than an afterthought you occasionally sync to - buys you several things that are otherwise expensive or impossible to bolt on later:

1. **Shareability for free.** Every meaningful view becomes a link a support agent, a teammate, or a user can send. This eliminates an entire category of "can you screen-share so I can see what you're seeing" support conversations.
2. **Bookmarkability.** Users can save a specific report configuration, a specific filtered dashboard, a specific search - and return to it days later exactly as they left it.
3. **Correct back/forward behavior.** If the URL changes every time the view meaningfully changes, the browser's native back button becomes a free undo stack for navigation-shaped actions - no custom undo logic required. (Lesson 4 covers the push/replace mechanics that make this work correctly rather than accidentally.)
4. **SSR and crawlability.** A server that receives a request can render the *exact* view that URL implies, because the URL fully describes it. Search engines can index individual filtered views, not just a generic landing page. (Lesson 9 goes deep on this.)
5. **Reload survives.** A hard refresh - accidental or intentional - doesn't dump the user back to a blank default state. This alone eliminates a common source of user frustration and rage-clicking.

None of these are exotic features you have to build. They're side effects that fall out automatically once state lives in a string the browser already knows how to persist, transmit, and restore.

## The workflow (copy this)

This is the decision procedure to run - mentally or literally, on paper - every time you're about to add a new piece of view state to a screen (a filter, a tab, a modal, a sort order, a wizard step, anything).

1. **Name the state precisely.** Not "filter state" - `selectedCategory`, `inStockOnly`, `sortOrder`. Vague names hide the fact that you're bundling several independent decisions into one.
2. **Run the paste test on it in isolation.** "If I paste a URL with this value baked in, into a fresh tab, should the resulting view reflect this value?" Answer yes/no/maybe for each piece of state separately - don't batch-decide for a whole feature at once, because different fields inside the same feature often get different answers (recall the search-box example: submitted query = yes, in-progress typing = no).
3. **For every "yes," write down what the state controls at render time.** This isn't implementation yet - it's confirming you understand what "restoring" this value actually means. ("If `sortOrder=price-desc` is in the URL, the product list is sorted by price descending on load, with no extra click required.")
4. **For every "no," confirm where it *does* live** - typically `useState`, a ref, or a form library's internal state - and make sure nothing later in the app accidentally tries to also stuff it in the URL "for consistency." Consistency is not the goal; correctness under the paste test is.
5. **For every "maybe," make the call explicitly and write down why**, rather than letting it default silently. Ambiguous cases are exactly where teams end up with inconsistent behavior across a codebase because three different engineers guessed three different answers over time.

You don't need any code to do this - it's a design pass you can run on a whiteboard or in a planning doc before a single line is written. That's deliberate: this lesson is about the *judgment call*, not the syntax. The syntax - `URLSearchParams`, `pushState`, path segments versus query strings - is Lessons 3 through 5.

## Produce the artifact

Before moving to the next lesson, produce a short **state inventory** for one real screen you know well - an app you use, an app you're building, or an app you maintain at work. This doesn't need to be formal; a table in a notes file is enough. For every piece of view state on that screen, capture:

| State | What it controls | Paste test verdict | Where it should live |
|---|---|---|---|
| e.g. `activeTab` | Which panel renders (Profile/Billing/Security) | Yes | URL |
| e.g. `isDropdownOpen` | Whether the nav dropdown is expanded | No | Component memory |
| e.g. `searchQuery` (submitted) | What results are shown | Yes | URL |
| e.g. `searchInput` (typed, not yet submitted) | What's currently in the text box | No (arguably) | Component memory |

Aim for at least six to eight rows, and deliberately include at least one "maybe" case where you have to make and justify a judgment call. Keep this artifact - Lesson 5 (serialization) and Lesson 7 (the full vocabulary of screen state) will both ask you to come back to it and formalize how each "yes" row actually gets encoded.

## Pitfalls

- **Treating "it's just UI state" as a reason to skip the URL.** Tabs, sort order, and open/closed panel states are dismissed as cosmetic surprisingly often, and then a user asks "why can't I link you to the exact tab I'm looking at" and there's no good answer. If it changes what's meaningfully on screen, it's a candidate - "just UI" is not an exemption.
- **Treating "it's complex to serialize" as a reason to skip the URL.** Difficulty of serialization is a Lesson 5 problem (how), not a Lesson 1 problem (whether). Don't let implementation friction silently override the paste test's verdict - solve the encoding, don't avoid the decision.
- **Putting everything in the URL "to be safe."** The paste test cuts both ways. Cramming transient interaction state (dropdown open, hover state, in-progress form typing, drag position) into the URL produces ugly, unstable links, adds unnecessary re-renders and history entries, and can leak information into a URL that shouldn't be shareable at all (see the next pitfall).
- **Forgetting that URLs are visible and shareable by default.** Anything sensitive - even mildly sensitive, like an internal customer ID or an unmasked email in a query param - is not a good citizen in a URL, because URLs end up in browser history, server logs, referrer headers, and screenshots. If a piece of state passes the paste test but is sensitive, that's a real tension to design around (often: put a non-sensitive lookup key in the URL and resolve it server-side), not a reason to abandon the paste test.
- **Confusing "the URL should reflect state" with "the URL should update on every keystroke."** Reflecting state and updating eagerly are different concerns - the former is what this lesson covers, the latter is a debouncing and history-pollution problem that Lessons 4 and 6 handle. Don't let "when to write" derail your thinking about "what to write."

## Terms used

- **URL (Uniform Resource Locator):** The address string identifying a resource, decomposed further in Lesson 2 into origin, path, query, and hash.
- **State:** Any value that determines what a screen renders. In this guide, specifically *view state* - state that affects the visible UI, as opposed to state like a WebSocket connection object that has no direct visual representation.
- **The paste test:** The heuristic introduced in this lesson - would a fresh tab loading only this URL string reproduce the intended view?
- **Client-side / in-memory state:** State held in the running JavaScript instance (e.g., `useState`, a class property, a closure variable) that does not persist across reloads or tab boundaries.
- **Serialization:** The act of converting in-memory state (an object, a boolean, a selected ID) into a URL-safe string representation. Covered mechanically in Lesson 5.
- **Deep link:** A URL that, when loaded cold, restores a specific, non-default state of the application - not just the homepage. Covered in full in Lesson 8.

## Going deeper

- Lesson 2 breaks the URL itself into its structural parts (path vs. query vs. hash) so you know *where* within a URL a given piece of state should be encoded.
- Lesson 3 gets hands-on with `window.location`, `URLSearchParams`, and `encodeURIComponent` to actually read and write these values.
- Lesson 6 returns to the "single source of truth" idea from this lesson's common-misconception callout and solves the feedback-loop problem that arises when both the URL and component state try to be authoritative at once.
- If you want outside reading: the MDN documentation on the [`URL` interface](https://developer.mozilla.org/en-US/docs/Web/API/URL) and on the [History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API) are the canonical references for the browser primitives this whole guide builds on - worth skimming now, even before Lesson 3 puts them to use.

## Check yourself

1. In your own words, what question does the paste test ask, and why is it phrased in terms of a *fresh tab* rather than just "is this state important"?
2. Give one example of view state that passes the paste test and one that clearly fails it, from an app you use regularly - and explain the failure mode you'd expect if the "should live in memory" one were wrongly put in the URL anyway.
3. Why is "the URL is a save file" a more useful mental model than "the URL is an address"?
4. A teammate says, "Let's put the logged-in user's session token in the URL so we can restore their session from a pasted link." Using this lesson's reasoning, what's wrong with that plan even though it technically passes a naive paste test?
5. Why does this lesson insist that, once state lives in the URL, the URL becomes the *only* true source for it rather than one of several places it's tracked?

<details><summary>Answers</summary>

1. It asks: if this exact URL is pasted into a brand-new tab with no prior session or memory, does the resulting rendered view match what the original user was looking at? It's phrased around a fresh tab specifically to strip away any assumption of leftover in-memory state - a fresh tab has *only* the URL to work with, which is precisely the constraint that reveals whether a piece of state is truly durable or just a session-local convenience.
2. Example: a filtered/sorted product list's filter and sort query params pass the test (paste the link, get the same filtered results); a "toast notification currently showing" or "which button was last hovered" fails it. If hover/toast state were force-fit into the URL, you'd get link pollution (long, unstable URLs that change on every mouse movement) and pasted links that trigger unwanted side effects (a toast popping up for someone who never triggered the original action).
3. "Address" implies a fixed, static destination - like a street address that just tells you where a building is. "Save file" implies the string itself *encodes a specific configuration of the view*, the way a game save file encodes exactly where your character is standing and what items you're carrying. The save-file framing is what correctly predicts that changing a filter or tab should change the URL, since you're saving a new configuration - an "address" framing doesn't obviously predict that at all.
4. It technically "passes" in the sense that pasting it would restore a logged-in view - but the paste test is about *view state a stranger should legitimately be able to reproduce*, not about credentials. URLs are logged by servers, stored in browser history, sent through referrer headers, and pasted into chat tools - none of which are safe places for a session token. The lesson's pitfall about sensitivity applies directly: pass the paste test, then separately check whether the value is safe to expose, and if not, redesign (e.g., a non-sensitive share key that the server resolves, rather than the credential itself).
5. Because if both the URL and a `useState` variable independently track the same value, they can drift out of sync - a click handler updates one but forgets the other, and now the UI shows something the address bar contradicts (or vice versa). Declaring the URL the single source of truth means any component state for that value should be *derived from* the URL on read, not maintained as a separate parallel copy - which is the only way to guarantee the two never disagree.

</details>

## TL;DR

- The URL is a serializable snapshot of the view, not just an address - treat it like a save file.
- **The paste test:** if pasting this URL into a fresh tab should reproduce the current view, that state belongs in the URL; if not, keep it in memory.
- Run the paste test per piece of state, not per feature - different fields in the same feature (submitted query vs. in-progress typing) often get different answers.
- Taking this seriously buys you shareability, bookmarkability, correct back/forward, SSR/crawlability, and reload-survival - all for free, without bespoke code for each.
- Once a value lives in the URL, the URL is its *only* source of truth - component state for it should be derived, not duplicated.
- Don't skip the URL just because serialization looks hard (that's a "how," solved in Lesson 5) - and don't cram everything into the URL just to be safe (transient interaction state doesn't belong there).
- URLs are visible and get logged/shared by default - a value can pass the paste test and still be unsafe to put in a URL (e.g., credentials, sensitive IDs).
- Next up: Lesson 2 breaks the URL into its structural parts so you know exactly *where* to encode each "yes."
