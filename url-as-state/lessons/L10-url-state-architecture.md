# Robustness, Validation, and URL-State Architecture
> The URL is a public API your users, bookmarks, and search engines call with whatever garbage they want — validate it like one.

**Tier:** 10/10 - Robustness, Validation, and URL-State Architecture | **Lesson handle:** `url-state-architecture`

## Intuition

Nine lessons in, you've learned to put state in the URL, sync it without loops, give every surface an address, and rebuild a screen from a cold link. That's the craft of *writing* good URLs. This lesson is about what happens after you ship — when the URL stops being something only your app produces and becomes something the entire world can produce *at* your app.

Think about every way a URL reaches your code that isn't "my own `pushState` call, freshly minted, five seconds ago":

- A user bookmarked it two years ago, before you renamed a query param.
- A user hand-edited `?page=3` to `?page=99999` or `?page=-1` out of curiosity.
- A user pasted a link from Slack where someone truncated it mid-paste.
- A crawler is requesting `?sort=';DROP TABLE--` because crawlers request everything.
- A QA engineer is fuzzing your app by mutating query strings in a loop.
- Your own future self shipped a v2 serialization format and forgot the v1 links still circulate.

None of these are edge cases in the "rare" sense — they are the *default* population of inbound traffic once a URL has existed for more than a day. A form field only ever receives what your own `<input>` produces, so you can get away with light validation. A URL has no such luxury: it is an endpoint anyone can hit with any string, indefinitely, forever. Treat it exactly like you'd treat a REST API's request parameters — because architecturally, that's what it is. The query string and path segments are your app's public, versionless, un-authenticated input surface.

The mental shift this lesson asks for: stop thinking of the URL as "the thing I write to sync my UI" and start thinking of it as "the thing strangers write to *invoke* my UI." Once state lives in the URL, the URL *is* an API contract, and every discipline that applies to APIs — validation, defaults, versioning, canonicalization, length limits — applies here too.

## What's actually happening

There are five distinct robustness concerns bundled under "URL-state architecture." They're easy to conflate, so let's separate them before writing any code.

**1. Validation** — the URL contains a value that is syntactically present but semantically wrong: `?page=abc`, `?sort=xyz` when only `price|name|date` are legal, `?userId=<script>`. Validation is the gate between "string that arrived in `location.search`" and "typed value your components are allowed to trust."

**2. Defaulting / fallback** — the URL contains *nothing* for a param, or contains something that failed validation. Either way you need a well-defined fallback, and that fallback must be a value the rest of your app already knows how to render — not a special "broken" state.

**3. Canonicalization** — multiple URLs can describe the *same* screen state (`?tags=a,b` vs `?tags=b,a`, `?page=1` vs no `page` param at all, trailing slash vs not). Canonicalization means picking one representative form and steering everyone toward it, so caches, SEO, and "is this the URL I already have" comparisons all agree.

**4. Versioning** — your serialization format for URL state will change as the app evolves. Old links, saved months ago, must still resolve to *something reasonable*, even if the format that produced them no longer exists in your codebase.

**5. Length and shape limits** — query strings and paths are not infinite. Practical browser and server limits exist (commonly cited safe target: keep full URLs under roughly 2000 characters for broad compatibility, though exact ceilings vary by browser, proxy, and server config — don't hard-code a number you haven't checked for your own stack). If a screen's state can grow unboundedly (a multi-select with hundreds of items, a rich filter tree), the URL is the wrong storage for the *overflow*, even if it's right for the common case.

Here's the decision flow that ties them together, applied every time a URL is parsed into state:

```mermaid
flowchart TD
    A["URL parsed on load / navigation"] --> B{"Param present?"}
    B -- No --> C["Apply default"]
    B -- Yes --> D{"Passes schema validation?<br/>(type, range, enum, format)"}
    D -- No --> E["Log/ignore invalid value,<br/>apply default"]
    D -- Yes --> F{"Is this the canonical form?<br/>(sorted, normalized, no redundant defaults)"}
    F -- No --> G["replaceState to canonical URL,<br/>then use validated value"]
    F -- Yes --> H["Use validated value directly"]
    C --> I["Render screen from resulting state"]
    E --> I
    G --> I
    H --> I
```

**Every param on every load passes through validate-or-default before canonicalize, never straight into render.**

Notice the shape: validation and defaulting collapse into the *same* fallback path. That's deliberate. From the component's point of view, "the param was missing" and "the param was present but garbage" should be indistinguishable — both produce the default. If you handle them differently (e.g., missing → default, invalid → error page), you've made a normal, expected event — an old bookmark, a hand-typed guess — feel like a crash to the user who triggered it.

> **Common misconception:** "I'll just validate on the way *out* — I control every `pushState` call, so the URL will always be well-formed." This is true right up until it isn't: a user bookmarks the URL, you ship a refactor two months later that renames `?filter=active` to `?status=active`, and now every bookmark from before the refactor is producing a URL your *current* code never would have written but must still *read*. Outbound control guarantees nothing about inbound. Validation on read is not optional just because your writer is disciplined.

### Versioning in practice

Versioning URL state doesn't usually mean sticking a literal `?v=2` in the query string (though you can, for complex serialized blobs). More often it means: your parser must tolerate the *shop of formats you have ever shipped*, not just the current one.

```mermaid
stateDiagram-v2
    [*] --> V1Format: link created 2024
    [*] --> V2Format: link created 2025
    [*] --> Malformed: hand-edited / truncated
    V1Format --> Normalizer: old key names,<br/>comma-joined array
    V2Format --> Normalizer: current key names,<br/>JSON-encoded array
    Malformed --> Normalizer: unrecognized shape
    Normalizer --> CanonicalState: coerced to one<br/>internal shape
    CanonicalState --> [*]: rendered + rewritten<br/>to current canonical URL
```

**Old, new, and broken URLs all funnel through one normalizer that outputs a single internal shape — the app never branches on "which format is this."**

The trick is that your *components* should never know a v1 format existed. The normalizer is the one place that knows about history; everything downstream only ever sees "current shape." When you rewrite the serialization format again next year, you extend the normalizer, not every consumer of the state.

## The workflow (copy this)

This is the pattern for taking any URL-derived state through validate → default → canonicalize, illustrated with a product-listing screen carrying `page`, `sort`, and `tags`.

**Step 1 — Define a schema per param, not per screen.** Each param gets: a type coercion, a legality check, and a default.

```js
const PAGE_DEFAULT = 1;
const SORT_DEFAULT = 'relevance';
const VALID_SORTS = new Set(['relevance', 'price-asc', 'price-desc', 'newest']);

function parsePage(raw) {
  const n = Number(raw);
  if (!Number.isInteger(n) || n < 1 || n > 500) return PAGE_DEFAULT;
  return n;
}

function parseSort(raw) {
  return VALID_SORTS.has(raw) ? raw : SORT_DEFAULT;
}

function parseTags(raw) {
  if (!raw) return [];
  const tags = raw.split(',').map(t => t.trim()).filter(Boolean);
  // cap array length — this is the "length limit" concern applied to one param
  return [...new Set(tags)].slice(0, 20).sort();
}
```

Every function is total: for *any* input, including `undefined`, `""`, `"NaN"`, or a 10,000-character string, it returns a legal value. No function ever throws. This is the single most important property of URL parsing code — a parser that can throw turns a mistyped bookmark into a white screen.

**Step 2 — Compose the parsers into one state object, once, at the top of the screen.**

```js
function stateFromURL(search) {
  const params = new URLSearchParams(search);
  return {
    page: parsePage(params.get('page')),
    sort: parseSort(params.get('sort')),
    tags: parseTags(params.get('tags')),
  };
}
```

Nothing else in the app calls `URLSearchParams` directly. `stateFromURL` is the one seam between "untrusted string" and "trusted app state" — same discipline as validating a request body once at your API boundary instead of scattering `req.body.foo` reads through business logic.

**Step 3 — Serialize back with the inverse function, and make it produce the canonical form.**

```js
function urlFromState(state) {
  const params = new URLSearchParams();
  if (state.page !== PAGE_DEFAULT) params.set('page', String(state.page));
  if (state.sort !== SORT_DEFAULT) params.set('sort', state.sort);
  if (state.tags.length) params.set('tags', [...state.tags].sort().join(','));
  const qs = params.toString();
  return qs ? `?${qs}` : '';
}
```

Two canonicalization rules are baked in here: omit params that equal the default (so `?page=1` and no param at all serialize to the *same* thing), and always sort the tags array before joining (so `?tags=b,a` and `?tags=a,b` produce identical output). This is what makes `urlFromState(stateFromURL(x))` idempotent — parse a URL, re-serialize it, and you either get the same string back or a strictly more canonical one, never a different-but-equivalent one.

**Step 4 — On load, if the incoming URL isn't already canonical, replace it.**

```js
function reconcileURL() {
  const canonical = urlFromState(stateFromURL(window.location.search));
  const current = window.location.search;
  if (canonical !== current) {
    window.history.replaceState(null, '', window.location.pathname + canonical);
  }
}
```

`replaceState`, never `pushState`, for this rewrite — the user didn't navigate anywhere, you're just tidying the address bar. If you `pushState` here, hitting back once does nothing (same content, just re-serialized), which trains users that back is broken.

```mermaid
sequenceDiagram
    participant Bookmark as Old bookmark<br/>?page=1&sort=relevance
    participant App as stateFromURL / urlFromState
    participant Bar as Address bar

    Bookmark->>App: load with redundant defaults
    App->>App: parse → {page:1, sort:'relevance', tags:[]}
    App->>App: serialize → "" (both are defaults)
    App->>Bar: replaceState(pathname) — strips redundant params
    Note over Bar: URL is now clean,<br/>back button unaffected
```

**Canonicalizing on load silently cleans up old or redundant URLs without adding a history entry.**

**Step 5 — Version the serialization format explicitly once it stops being trivial.** For simple flat params, the "tolerate old key names" approach in the normalizer above is enough. For anything you JSON-encode and stuff into one param (a saved filter tree, a wizard's full draft), add an explicit version tag inside the encoded value itself, not just structural guessing:

```js
function encodeFilters(filters) {
  return btoa(JSON.stringify({ v: 2, ...filters }));
}

function decodeFilters(raw) {
  try {
    const data = JSON.parse(atob(raw));
    if (data.v === 1) return migrateV1(data);
    if (data.v === 2) return data;
    return DEFAULT_FILTERS; // unknown future version — don't guess, default
  } catch {
    return DEFAULT_FILTERS; // malformed base64/JSON — don't guess, default
  }
}
```

The `try/catch` matters as much as the version check: `atob` and `JSON.parse` both throw on garbage input, and garbage input is exactly what a truncated paste or a manually edited URL produces.

## Produce the artifact

Build a small **URL-state audit** for one real screen in your own app (or the product-listing example above if you don't have one handy). Write it as a short markdown table plus a paragraph, and keep it — this is the artifact you'd hand to a teammate before they touch that screen's URL params.

For each param currently in the URL, capture:

| Param | Type | Valid range/enum | Default | Canonical form rule | What happens on garbage input |
|---|---|---|---|---|---|
| `page` | integer | 1–500 | 1 | omitted when equal to default | clamps to default, no error |
| `sort` | enum | `relevance,price-asc,price-desc,newest` | `relevance` | omitted when equal to default | falls back to default |
| `tags` | string array | dedup, max 20 items | `[]` | sorted, comma-joined, dedup'd | truncated to 20, unknown values kept (tags are user-defined) |

Then write one paragraph answering: **if every param on this screen were hit simultaneously with the worst plausible input (missing, wrong type, out-of-range, absurdly long, or from a URL format you shipped two versions ago) — does the screen render a sensible default view, or does something break?** If you can't answer "renders a sensible default view" honestly, that's your next fix, not a hypothetical.

## Pitfalls

- **Validating only on write, never on read.** Covered above — the classic false sense of security. Your `pushState` calls being clean says nothing about the URLs that already exist in the wild.
- **Letting an invalid param crash the parse instead of degrading it.** `Number('abc')` is `NaN`, and `NaN` silently poisons anything arithmetic downstream (`page * pageSize` becomes `NaN`, which becomes "0 results" or an infinite-scroll loop) unless you explicitly check `Number.isInteger` before trusting it.
- **Treating "missing" and "invalid" differently when the user experience should be identical.** If a missing `sort` shows the default view but an invalid `sort` shows an error banner, you've punished the person who mistyped a URL more than the person who didn't provide one at all — with no actual difference in how "wrong" their state is.
- **No length cap on array-shaped or user-generated params.** A multi-select filter with no cap will eventually produce a URL a share sheet truncates, a server rejects, or a browser refuses to store in history. Cap it, and once capped, decide *explicitly* where the overflow goes (dropped silently vs. moved to a POST body / server-side saved-view id) rather than discovering the limit in production.
- **Silently mutating state without ever fixing the address bar.** If your app corrects an invalid `?page=-5` to `page: 1` internally but leaves `?page=-5` sitting in the address bar, the user's next copy-paste of that URL reproduces the same correction dance instead of pointing at the clean state they're actually looking at. Canonicalize the *visible* URL, not just the in-memory state.
- **Version-bumping the serialization format and deleting the old parser.** The whole point of versioning is that old links keep working. If you replace rather than extend the normalizer, every link shared before the bump silently starts rendering the default view instead of what the user actually saved — indistinguishable, from their side, from data loss.
- **Assuming validation is only about malice.** Most bad URL input isn't an attacker — it's a stale bookmark, a truncated paste, a hand-edited query string out of curiosity, or your own QA suite. Design for the boring failure modes first; they're the ones that happen constantly, not the rare ones that happen occasionally.

## Terms used

- **Canonicalization** — reducing multiple URLs that represent the same logical state to one preferred, consistent form (used for caching, SEO `<link rel="canonical">`, and equality checks).
- **Schema validation** — checking that a value's type, range, or set membership matches what's expected before trusting it, as opposed to just checking it's non-empty.
- **Total function** — a function defined for every possible input in its domain, never throwing or returning undefined for edge cases; the property URL parsers must have.
- **Serialization versioning** — tagging or structurally distinguishing encoded state so old formats can still be decoded (and migrated) after the current format has changed.
- **Idempotent serialization** — parsing then re-serializing a value yields the same (or an equally valid, more canonical) result every time, rather than drifting.
- **Length/shape limit** — a hard ceiling on how large or deeply structured a piece of URL state is allowed to grow, enforced before serialization rather than discovered at a browser/server boundary.

## Going deeper

- Read your target deployment's actual limits before picking a length budget: browser address-bar behavior, any CDN/reverse-proxy URL-length caps, and server framework defaults can all differ — "under ~2000 characters" is a widely cited *rule of thumb* for broad compatibility, not a spec guarantee, so verify for your own stack rather than trusting a number from a blog post (this lesson included).
- Look at how your framework's router (Next.js, React Router, SvelteKit, etc.) exposes "invalid param" — many give you a typed loader/params object already, and the validate-or-default work in this lesson often maps directly onto that layer instead of a hand-rolled `URLSearchParams` pass.
- If a screen's state genuinely can't fit safely in a URL (a saved filter tree with unbounded depth, a large multi-select), look at "saved view" patterns: the URL carries a short opaque id (`?view=abc123`), the full state lives server-side or in local storage, and you get shareability back without the length problem — a deliberate trade-off, not a workaround.
- Revisit Lesson 8 (Deep Linking and Restoring Application State) — the validate/default logic in this lesson is the same discipline applied one level deeper: there you handled "the param is missing or points at data that doesn't exist," here you handle "the param itself is malformed, from a format you may not even recognize."

## Check yourself

1. Why should "param is missing" and "param is present but invalid" usually route to the *same* fallback behavior instead of being handled differently?
2. What makes a URL parser "total," and why does that property matter more for URL state than for, say, a form's `onChange` handler?
3. Give a concrete example of two different query strings that should canonicalize to the same URL, and explain the rule that makes them equivalent.
4. Why is `replaceState` the correct choice when the app rewrites an old or redundant URL into its canonical form, rather than `pushState`?
5. When you bump a serialized-state format from v1 to v2, what's the risk of deleting the v1 parsing/migration code once v2 ships?

<details><summary>Answers</summary>

1. Because from the *user's* perspective both are the same event — "I ended up here without providing a valid value for this param" — whether that's an old bookmark, a hand-typed guess, or simply never having set it. Treating invalid input as an error rather than a normal default case punishes accidental mistakes more harshly than never having specified the param, with no real difference in severity.
2. A total parser returns a legal, defined value for *every* possible input string, including empty, malformed, absurdly long, or wrong-type input, and never throws. It matters more for URL state because a form's `onChange` only ever receives values your own UI produced (constrained by whatever input control triggered it), while a URL can arrive from anyone, at any time, in any shape — there's no upstream control over what a URL parser must accept.
3. `?page=1` (or `page` omitted entirely) and `?tags=a,b` vs `?tags=b,a` are both examples: `page=1` equals the default, so omitting it and setting it explicitly should serialize identically; `tags=a,b` and `tags=b,a` describe the same *set* of tags, so sorting the array before serializing makes both inputs produce the same canonical output.
4. `replaceState` doesn't add a history entry. Rewriting to a canonical form is a cleanup of the address bar, not a user-initiated navigation — if you used `pushState`, the user would need to hit "back" an extra time to leave the page, and that back-press would appear to do nothing (same rendered content, just a different query string), which reads as a broken back button.
5. Every link shared or bookmarked while the app was on v1 immediately breaks — not with an error, but silently, by falling through to whatever default state your parser uses for "unrecognized version." Users can't tell the difference between "my saved link stopped working" and normal default behavior, so the data loss is invisible until someone notices their filters, view, or draft is gone.

</details>

## TL;DR

- The URL is a public, un-authenticated, versionless API surface — validate every param on read, every time, regardless of how disciplined your own `pushState` calls are.
- Every URL parser must be a **total function**: legal output for any input, never a throw, never `NaN`/`undefined` leaking into render.
- Collapse "missing" and "invalid" into the same fallback path — don't make a mistyped bookmark feel like an error state.
- **Canonicalize**: omit params equal to their default, normalize order/casing/dedup for compound values, so equivalent states produce identical URLs.
- Rewrite non-canonical incoming URLs with `replaceState` on load — never `pushState`, since nothing was navigated.
- **Version** any nontrivial encoded state explicitly (a `v` field inside the payload); extend the normalizer for new formats rather than deleting support for old ones — old links must keep resolving.
- Cap the size of unbounded URL state (long arrays, deep filter trees) before serialization; if a screen's state genuinely can't fit, use a saved-view id instead of raw URL state.
- Don't guess a safe length limit from memory — verify your actual stack's browser/proxy/server ceilings.
- Build one validate → default → canonicalize seam per screen (`stateFromURL` / `urlFromState`), and make every component downstream trust it completely instead of re-parsing.
