# Serialization: Query Params vs. Path Segments
> Decide where a piece of state lives in the URL, and settle on one honest way to write each data shape as text.

**Tier:** 5/10 - Serialization: Query Params vs. Path Segments | **Lesson handle:** `serialization-query-vs-path`

## Intuition

By lesson 4 you can already move state into the URL and move the browser through history correctly. This lesson is about a decision you make dozens of times per app: when a piece of state gets promoted to the URL, *where in the URL does it go*, and *how do you spell it*?

Two separate questions hide inside "serialization," and conflating them is the source of most bad URLs you've ever seen:

1. **Placement** — does this value belong in the path (`/products/42`) or the query string (`?sort=price`)?
2. **Encoding** — given it's going in the query string, how do you write a boolean, a list, or a nested object as flat text?

Think of a URL like a sentence. The path is the *subject* — it names the one primary thing you're looking at, and it reads left to right as a hierarchy: broader to narrower. The query string is a set of *modifiers* — adjectives you can add, remove, or reorder without changing which noun you're talking about. `/products/42?tab=reviews&sort=recent` reads as "product 42, reviews tab, sorted recent" — the sentence still parses if you drop `sort=recent`, but it stops parsing if you drop `42`.

That's the whole test, spelled out: **if removing the value should still leave you looking at "the same thing, with a default," it's a query param. If removing the value means you're no longer looking at a thing at all, it's a path segment.**

## What's actually happening

### Path segments: identity and hierarchy

A path segment answers "what am I looking at." It's required, it's ordered, and each segment usually only makes sense in light of the ones before it — `/orgs/acme/teams/eng` requires you to already know the org before the team means anything. Path segments are also what servers, CDNs, and route-matchers use to decide *which* code even runs — in a server-rendered or file-based-routing app, `/products/42` and `/products/99` are different route matches, potentially hitting different cache keys, different loader functions, different `<title>` tags.

Good candidates for the path: resource IDs (`/orders/8842`), resource slugs (`/blog/why-urls-matter`), and named views that change the whole page shell (`/settings/billing` vs `/settings/team`).

### Query params: modifiers and options

A query param answers "how am I looking at it, and what else is turned on." Order among query params never matters (`?sort=price&page=2` means exactly the same thing as `?page=2&sort=price`), each one is optional and gets a sane default when absent, and any subset can be missing without breaking the page's identity.

Good candidates for the query string: filters (`?category=shoes`), sort and pagination (`?sort=price&page=2`), view toggles (`?compact=true`), and search terms (`?q=blue+sneakers`).

### The hash gets a brief mention, then we move on

Lesson 2 already covered the hash's traditional roles (in-page anchors, and pre-2014 client routing). It is almost never the right place for filter/sort/pagination state today, because it isn't sent to the server and is invisible to most tooling that inspects URLs (analytics, link previews, server logs). Treat it as spoken for by anchors and scroll position; this lesson is entirely about the path/query decision.

### The gray zone, and how to resolve it

Some state sits right on the boundary. Is a search query (`?q=running+shoes`) a "modifier" of a `/search` page, or is it the identity of what you're looking at? Convention has settled this one for you — search terms almost always live in the query string, because "the search page" is the stable identity and the term is a filter on it. The path stays `/search`; only `q` changes.

A trickier one: a single selected item in a list, like a highlighted row or an open detail panel. Is `/inbox/message-5021` (path) or `/inbox?selected=5021` (query) correct? Both are defensible, and the deciding question is whether selecting a different item is *materially the same page* (same layout, same list, same fetch, just highlighting differently) or *a different page* (a full detail view, its own loading state, arguably its own analytics pageview). Master-detail views where the "detail" is a big standalone experience lean path (`/inbox/message-5021`, and plenty of email clients do exactly this); lightweight highlighting on an otherwise unchanged list leans query (`?selected=5021`).

> **Common misconception:** "Path segments are for required things, query params are for optional things — that's the whole rule, so just check if a default exists." A default existing is necessary but not sufficient. `/products/:id` has no sensible default (there's no "default product"), which is why it must be a path segment — but the deeper reason isn't the absence of a default, it's that a *different* product ID means a *different page*, with its own title, its own fetch, its own back-button-worthy identity. Meanwhile something like a wizard's current step (`?step=2`) may have no default worth calling "correct" either, yet it still belongs in the query string, because step 2 and step 3 are the same page in a different configuration, not two different pages. Ask "is this the subject or a modifier," not "does this have a default."

```mermaid
flowchart TD
    A["New piece of state needs a URL home"] --> B{"Does changing this value mean\nthe user is looking at a\ndifferent *thing* entirely?"}
    B -->|"Yes — different resource,\ndifferent title, own identity"| C["Path segment\n/resource/:id"]
    B -->|"No — same page,\ndifferent configuration"| D{"Is order among values\never meaningful, or does removing\nit invalidate the page?"}
    D -->|"Removing it breaks\nwhat 'the page' means"| C
    D -->|"Removing it just\nreverts to a default"| E["Query param\n?key=value"]
```
**One test — "same thing, different flavor" goes in the query string; "genuinely different thing" goes in the path.**

### Encoding non-string values

Once you know a value belongs in the query string, `URLSearchParams` (lesson 3) only speaks one native type: strings. Everything else needs a house convention, applied consistently across your app, or your URLs become a grab-bag of one-off spellings that your own code can't parse reliably.

**Booleans.** Two conventions dominate; pick one and stay consistent.

- *Presence-as-true*: the key existing at all means true; absence means false. `?compact` (no `=value` needed) or `?compact=1`. Terse, but it can't naturally represent an explicit `false` — you have to fully omit the key to mean false, which is fine until some other code path needs to distinguish "explicitly false" from "never set."
- *Explicit string*: `?compact=true` / `?compact=false`. Verbose but unambiguous, and it round-trips through `JSON.parse` boolean coercion without special-casing. This is the safer default for most apps — pick this one unless you have a specific reason not to.

Never write `?compact=""` (empty string) intending false — an empty string is falsy in JS but `URLSearchParams.get()` returns the string `"false"` for the explicit-string form only if you wrote it, and returns `""` (also falsy, but a *different* falsy, and a footgun if you ever do `Boolean(value)` vs. `value === "true"` inconsistently across the codebase).

**Arrays.** Three real options, and each is genuinely used in production, so know all three:

- *Repeated keys*: `?tag=red&tag=blue&tag=green`. This is what `URLSearchParams.getAll('tag')` is built for, and it's the most "native" feeling in the URLSearchParams API. It's also what HTML `<form>` multi-selects produce natively, and what most backend frameworks parse into an array automatically.
- *Delimited string*: `?tags=red,blue,green`. More compact for long lists, easy to eyeball, but you own the split/join and must pick and escape a delimiter that can't appear in a value (commas inside a tag name will break this silently unless you escape them).
- *Indexed/bracket keys*: `?tags[0]=red&tags[1]=blue` or `?tags[]=red&tags[]=blue`. Common in PHP/Rails-style backends and some query-string libraries (`qs` on the Node ecosystem), rarer in plain browser JS. Only reach for this if your backend or a query-string library already expects it — don't invent it yourself.

Default to repeated keys when you're using `URLSearchParams` directly, since it's a first-class citizen of the API you're already using — no custom parsing code, no delimiter-escaping bugs.

**Nested/structured state.** The query string is fundamentally flat — keys map to strings (or repeated strings). You have three honest ways to represent a nested object, in ascending order of how much you should resist reaching for them:

- *Prefix-flatten*: turn `{ price: { min: 10, max: 50 } }` into `?priceMin=10&priceMax=50`. Best option for shallow, known-shape state — still fully readable and diffable by a human glancing at the address bar.
- *Dot or bracket paths*: `?price.min=10&price.max=50` or `?price[min]=10&price[max]=50`. Reasonable when the nesting is one level deep and a library on your stack already parses this shape.
- *JSON blob, then URL-encode it*: `?filters=%7B%22price%22%3A%7B%22min%22%3A10%7D%7D`. This is the escape hatch for genuinely deep or dynamic structures (a saved-search builder with arbitrary nested boolean logic, for instance) — but it costs you readability (nobody can eyeball that URL and know what it means), it costs you length (JSON is verbose and then gets percent-encoded on top, tripling the byte count), and it costs you partial-updatability (changing one nested field means decode → mutate → re-encode → re-write the whole param, you can't just set one key). Reach for this last, and only when the shape is genuinely too dynamic to flatten.

```mermaid
flowchart TD
    A["Value needs to go\nin the query string"] --> B{"What shape is it?"}
    B -->|Boolean| C["Explicit string:\n?flag=true / ?flag=false"]
    B -->|"Array of primitives"| D["Repeated keys:\n?tag=a&tag=b"]
    B -->|"Shallow known object"| E["Prefix-flatten:\n?priceMin=10&priceMax=50"]
    B -->|"Deep / dynamic shape"| F["JSON blob, URL-encoded\n(last resort — costs\nreadability + length)"]
```
**Pick the least-clever encoding that fits the shape — readability degrades in that exact order, left to right.**

### Canonical form: one shape per state

A URL is only as shareable as it is *predictable*. If your app treats `?sort=price` and `?sort=Price` and `?sort=price&sort=name` as valid-but-different, you've made every URL ambiguous — two links can point at "the same" view and look nothing alike, which breaks caching, breaks deduping in analytics, and breaks any code that compares URLs for equality (like a "you're already here" check before pushing a duplicate history entry).

The fix is to always write out through one function — call it `buildURL(state)` — that takes your component state and always produces the exact same string for the exact same state: same key order, same casing, same encoding, omitting keys that are at their default value rather than writing them explicitly. That last part matters for compactness: don't write `?page=1&sort=default` if `1` and `default` are already what happens when the params are absent — a canonical URL is the *shortest* URL that still means the same thing.

## The workflow (copy this)

1. **List every piece of state that's a candidate for the URL** (you did the paste-test triage for this back in lesson 1 — reuse that list).
2. **For each one, ask the placement question**: does changing this value mean the user is looking at a different *thing*, or the same thing configured differently? Different thing → path segment. Same thing, different flavor → query param.
3. **For path segments**, decide the order (broad → narrow, matching your route hierarchy) and whether you're using an ID or a slug (slugs are more readable and shareable; IDs are more stable if the name can change — lesson 8 covers what to do when a slug goes stale).
4. **For query params**, pick an encoding per data shape** using the decision tree above, and write it down somewhere durable — a comment at the top of your URL-state module is enough. This is the one-time decision that keeps you from re-litigating "comma or repeated key?" every time you add a filter.
5. **Write one `buildURL(state)` function** that every "push new URL" call site goes through, and one `parseURL(searchParams)` that every "read state from URL" call site goes through. Never hand-assemble a query string with template literals at a random call site — that's how canonical form rots.
6. **Verify canonical form**: build the same logical state two different ways (e.g., set `tags` as `['blue','red']` vs `['red','blue']` if order shouldn't matter) and confirm `buildURL` produces byte-identical output, or a deliberately-normalized one (e.g., always sorted).

## Produce the artifact

Write a small `urlState.ts` (plain JS is fine too) covering one realistic screen — a product listing with a category (path), and search term, sort, page, an `inStock` boolean, and a multi-select `tags` array (all query params):

```js
// Route shape: /products/:category
// Query shape: ?q=&sort=&page=&inStock=&tag=&tag=...

const DEFAULTS = { sort: 'relevance', page: 1, inStock: false };

function parseURL(pathname, search) {
  const category = pathname.split('/')[2] ?? null; // path segment
  const params = new URLSearchParams(search);

  return {
    category,
    q: params.get('q') ?? '',
    sort: params.get('sort') ?? DEFAULTS.sort,
    page: Number(params.get('page') ?? DEFAULTS.page),
    inStock: params.get('inStock') === 'true',
    tags: params.getAll('tag'), // repeated-key array convention
  };
}

function buildURL(state) {
  const params = new URLSearchParams();

  if (state.q) params.set('q', state.q);
  if (state.sort !== DEFAULTS.sort) params.set('sort', state.sort);
  if (state.page !== DEFAULTS.page) params.set('page', String(state.page));
  if (state.inStock !== DEFAULTS.inStock) params.set('inStock', 'true');
  for (const tag of [...state.tags].sort()) params.append('tag', tag); // sorted = canonical

  const qs = params.toString();
  return `/products/${state.category}${qs ? `?${qs}` : ''}`;
}
```

Verify it by hand: `buildURL({ category: 'shoes', q: '', sort: 'relevance', page: 1, inStock: false, tags: ['red','blue'] })` should produce `/products/shoes?tag=blue&tag=red` — no `q`, `sort`, `page`, or `inStock` written because they're all at default, and `tags` sorted for canonical order regardless of input order. Feed `parseURL` that same output and confirm you get back an equivalent state object (`page` as the *number* `1`, not the string `'1'` — a frequent bug, since every `URLSearchParams` value is a string until you cast it).

## Pitfalls

- **Writing every param even at default value.** `?sort=relevance&page=1&inStock=false&q=` next to the same page without params — both mean the same state, but they're different strings, so they look like different URLs to caches, analytics, and history-dedup checks. Omit defaults.
- **Silently switching array encodings mid-app.** One filter uses `?tag=a&tag=b`, another uses `?colors=red,blue` — now `parseURL` needs two different code paths and every new engineer has to relearn which filter uses which convention. Pick one array encoding for the whole app.
- **Forgetting to cast types on read.** `URLSearchParams.get('page')` always returns a string or `null`, never a number. `state.page === 1` will be false forever if `state.page` is the string `'1'` — cast explicitly (`Number(...)`) at the parse boundary, once, so the rest of your app never has to think about it.
- **JSON-blobbing state that didn't need it.** A single-select category filter does not need `?filters=%7B%22category%22%3A%22shoes%22%7D` — that's a path segment or a plain `?category=shoes` pretending to be more complex than it is. Reach for JSON only when flattening genuinely fails (arbitrary-depth nesting).
- **Using a path segment for something with no stable identity.** `/products/sort/price/page/2` looks path-like but `sort` and `page` are modifiers, not identity — two different URLs (`/products/sort/price` and `/products/sort/name`) now look like different *routes* to your router when they're really the same page with a different config. This also breaks route matching and caching in server-rendered apps, since each distinct path is treated as a distinct cacheable resource.
- **Commas or reserved characters inside a delimited value, unescaped.** `?tags=red,white & blue` breaks silently if a tag itself contains a comma or an `&` — either escape with `encodeURIComponent` per-item before joining, or switch to repeated keys, which sidesteps the whole problem.

## Terms used

- **Path segment** — a `/`-delimited piece of the URL's path, conventionally used for the resource's identity and hierarchy (e.g., `products` and `42` in `/products/42`).
- **Query param** — a `key=value` pair after the `?`, conventionally used for optional modifiers to the page's configuration (filters, sort, pagination).
- **Canonical URL** — the one agreed-upon exact string for a given logical state; omits defaults, uses consistent key order and casing, so equal states always produce equal strings.
- **Repeated keys** — the array-encoding convention where the same query key appears multiple times (`?tag=a&tag=b`), read back with `URLSearchParams.getAll(key)`.
- **Prefix-flatten** — encoding a shallow nested object by prefixing each leaf's key with its parent's name (`price.min` → `priceMin`), keeping the query string flat.
- **Slug** — a human-readable, URL-safe identifier for a resource (e.g., `why-urls-matter`), used in path segments as an alternative to a raw numeric ID.

## Going deeper

- Compare how a few production apps you already use split path vs. query — an e-commerce category+filter page, a project-management board with a view + filters, a code host's repo+branch+path. Notice which library-style array encoding each uses (repeated keys are extremely common; watch for `qs`-style bracket notation on Node/Rails-flavored backends).
- Look at how your router library (if any) documents "search params" vs. "path params" — most modern client routers (React Router, TanStack Router, Next.js) give you separate, typed accessors for the two, which is itself evidence that the framework authors consider them semantically distinct, not just "two places to put a string."
- If you use TypeScript, try modeling your `buildURL`/`parseURL` pair with a schema library (e.g., Zod) so the parse step gives you compile-time-checked, runtime-validated state instead of hand-written casts — this previews lesson 10's validation theme.

## Check yourself

<details>
<summary>1. A blog has posts with numeric IDs and human-readable slugs. Why might `/blog/42-why-urls-matter` (ID + slug combined) be a reasonable path design, and where would you put a `?ref=newsletter` tracking param on top of it?</summary>

Combining ID and slug in one segment gives you a stable lookup key (the ID never changes even if the title does) while still being readable and SEO-friendly (the slug). Since the ID is authoritative, you can 404-or-redirect on slug mismatch (lesson 10 territory) without breaking the link. `ref=newsletter` is a modifier that doesn't change which post is being viewed, so it's a query param: `/blog/42-why-urls-matter?ref=newsletter`.
</details>

<details>
<summary>2. Why is presence-as-true (`?compact` with no value) risky for a boolean that a future feature might need to explicitly set to false via a link?</summary>

Presence-as-true can only express "on" (key present) or "unspecified" (key absent) — it has no way to write "explicitly off" as opposed to "just using the default." If a later feature needs to force `compact=false` regardless of the user's saved default, there's no way to encode that intent; the explicit-string convention (`?compact=false`) doesn't have this gap.
</details>

<details>
<summary>3. You're encoding a multi-select filter with values that are free-text user tags (so they might contain commas or ampersands). Which array encoding avoids escaping headaches, and why?</summary>

Repeated keys (`?tag=red%2Cwhite&tag=blue`) — each value is independently URL-encoded by `URLSearchParams` itself, so a comma or ampersand *inside* one tag never collides with the delimiter between tags. A comma-joined string (`?tags=red,white,blue`) has no delimiter to separate a real comma-in-a-value from a comma-as-separator without a manual escaping scheme.
</details>

<details>
<summary>4. What makes a URL "canonical," and name one concrete bug that non-canonical URLs cause.</summary>

Canonical means one logical state always serializes to exactly one string — consistent key order, consistent casing, defaults omitted, structured values (like arrays) in a fixed order. A concrete bug: a "prevent duplicate history entries" check that compares `location.search` before deciding push vs. replace will fail to detect that two differently-ordered-but-equal URLs are "the same," pushing a spurious history entry the user then has to back through twice.
</details>

<details>
<summary>5. Why is a JSON-blob query param the "last resort" rather than a default choice, even though it can represent anything?</summary>

It sacrifices the three things query strings are good at: human readability (nobody can parse `%7B%22price%22...` at a glance), compactness (JSON plus percent-encoding roughly triples the character count versus flat keys), and partial updatability (changing one nested field requires decode-mutate-reencode-rewrite of the whole blob, rather than a single `params.set`). It should only be used when the shape is genuinely too dynamic or deep to flatten into prefix keys.
</details>

## TL;DR

- **Path segment vs. query param** comes down to one test: does a different value mean a *different thing* (path) or the *same thing, differently configured* (query)?
- Path segments are ordered, required, and hierarchical (`/orgs/acme/teams/eng`); query params are unordered, optional, and default-able (`?sort=price&page=2`).
- The hash is spoken for by anchors/scroll — don't put filter/sort/pagination state there.
- **Booleans**: prefer explicit strings (`?flag=true`/`?flag=false`) over presence-as-true — it's the only form that can express an explicit false.
- **Arrays**: prefer repeated keys (`?tag=a&tag=b`, read via `getAll`) — native to `URLSearchParams`, no delimiter-escaping bugs.
- **Nested state**: prefix-flatten shallow objects (`priceMin`/`priceMax`); reach for a URL-encoded JSON blob only when the shape is genuinely too dynamic to flatten.
- **Canonical form**: one `buildURL`/`parseURL` pair per app, omit values already at default, use a fixed order for arrays — so equal states always produce byte-identical URLs.
- Cast types at the parse boundary (`Number(...)`, `=== 'true'`) once, so the rest of the app never touches raw strings from `URLSearchParams`.
