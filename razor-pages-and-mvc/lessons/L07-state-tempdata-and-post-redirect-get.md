# State and the POST-Redirect-Get Loop

> Why PRG exists, TempData's real cookie-based mechanics and size ceiling, Peek vs Keep, the session provider, and deciding where a given piece of state actually belongs.

**Tier:** Advanced
**Lesson handle:** L07-state-tempdata-and-post-redirect-get

## Intuition

Imagine a diner where every order goes through a single order pad, and the waiter tears off the top sheet and hands it to the kitchen the instant it's written. There is no "current order" sitting on the table waiting to be modified — once the sheet is torn off, it's gone, and the table's next request starts a brand-new blank sheet. That's HTTP. Every request is a fresh sheet of paper. The server that handled your POST five seconds ago remembers nothing about you when your next GET arrives; it has no notion of "the order I was just working on," only the request in front of it right now.

Now picture what happens if you don't respect that. A customer places an order, the waiter walks it to the kitchen, and — because the customer is impatient — they hit the little bell on the table again, expecting to see the same "order confirmed" screen the waiter showed them a moment ago. If the diner's process is "re-run whatever the last button press was," ringing the bell twice submits the order twice. This is the browser-refresh problem in miniature: if a POST request's response is the confirmation page itself, then hitting refresh doesn't reload a page — it *resubmits the form*. Your browser even warns you about this ("Confirm form resubmission") because it knows POST isn't safe to repeat blindly.

The fix diners actually use — and the fix this rung teaches — is to never let the confirmation screen *be* the direct output of the order. Instead: the waiter takes the order (POST), walks away and does the work, then comes back not with a "your order is confirmed" printout tied to that exact bell-ring, but by pointing you to a numbered pickup counter (a redirect) where a completely separate, freely-repeatable lookup (a GET) shows you the status. Ring the bell a hundred times after that and nothing new happens — you're not re-submitting an order, you're re-reading a receipt. That's POST-Redirect-GET: the POST never renders a page directly; it always ends by sending the browser to fetch a fresh GET, and a GET is safe to repeat forever.

But there's a wrinkle the diner analogy exposes if you push on it. How does the pickup counter know to say "Order #482 confirmed, thank you!" instead of just "here's your receipt" with no acknowledgment at all? The counter didn't receive the order — the kitchen did, in a different conversation entirely. Somebody has to carry one message, one time, from the POST conversation to the very next GET conversation, and then let it evaporate. That single-hop delivery service is what `TempData` is for, and understanding it means understanding that it is not a cache, not a cookie you control directly, and not a place to store things you actually care about keeping. It's a note passed exactly once, from one request to the request immediately following it, and then thrown away — unless you specifically ask to keep it a little longer.

## What's actually happening

**Why statelessness forces the pattern, not just recommends it.** HTTP requests carry no memory of each other by default. A Razor Page handler or an MVC action that returns rendered HTML directly in response to a POST is handing the browser a page whose *existence* is now tied to that specific POST having happened. The browser doesn't know that; all it knows is "the last thing that produced this screen was a POST to this URL with this body." Refresh, and it offers to repeat exactly that — same body, same side effects, potentially a duplicate order, a duplicate comment, a double-charged card. The only way to make a page **safely refreshable** is to make sure the thing sitting in the address bar and in browser history is the result of a GET, because GET is defined (by convention, and by how browsers behave) as safe to repeat without consequence. So after a POST does its work, the handler's very last act should not be "render a view" — it should be "send a redirect," which causes the browser to issue a brand-new GET to some other URL. *That* GET is what gets rendered, and *that* is what refresh safely re-runs.

**The two navigation calls that make this real.** In Razor Pages, that redirect is `RedirectToPage(...)` — you met its relative and absolute forms in L02. In MVC, the equivalent is `RedirectToAction(...)`, naming an action (and optionally a controller) rather than a page. Both do the identical job: end the POST handler by returning a redirect result instead of a rendered view, so the browser's next move is an independent GET.

**The problem this creates, and the problem TempData solves.** Once you commit to PRG, you've solved double-submission, but you've created a new one: the handler that did the actual work (say, saving a new record) is not the handler that renders the page the user ends up looking at. If you want that landing page to say "Saved!" — a one-time flash message — where does that string live between the POST handler finishing and the GET handler starting? It can't be a local variable; that memory is gone the instant the POST request finishes. It needs to survive exactly one redirect and then, ideally, disappear so it doesn't reappear if the user refreshes *that* page too.

`TempData` is a dictionary-shaped API (`TempData["Message"] = "Saved!"` in the POST handler, `TempData["Message"]` read back out in the GET handler) built specifically for that one-hop lifetime. It reads and writes like an in-memory dictionary, which is exactly what makes it dangerous to reason about carelessly — it doesn't *feel* like it's leaving the process, but it is.

**How TempData actually gets from one request to the next.** There is no shared memory between the POST request and the GET request that follows a redirect — they're two separate round trips to the browser and back, and in a real deployment they might not even land on the same server process. So the data has to travel somewhere the browser will hand it back on the very next request: a cookie. The default TempData provider is `CookieTempDataProvider`, and its mechanics matter because they explain every weird failure you'll eventually hit:

- The dictionary's contents are serialized, then encrypted using `IDataProtector` — ASP.NET Core's built-in data protection system, the same subsystem behind other framework-issued cookies. This means the cookie's contents aren't just opaque to a casual reader; they're cryptographically protected against tampering and (depending on configuration) against being read at all outside your app.
- The encrypted payload is Base64Url-encoded, because cookie values need to be safe ASCII text, not arbitrary bytes.
- The result is written into one or more cookies, **chunked** if the payload doesn't fit in one — because individual cookies have a practical size ceiling, commonly cited as roughly **4096 bytes**. TempData respects that ceiling by splitting across multiple cookies when needed, but the ceiling is still real: there's a point past which the data plain does not fit, chunking or not, once you account for encryption and encoding overhead inflating the payload beyond the raw string length you typed.
- Deliberately, the payload is **not compressed**. This looks like a missed optimization until you know why: compressing data that mixes attacker-influenced content with secret content, then observing the compressed size, is exactly the mechanism behind the CRIME and BREACH class of attacks — an attacker can sometimes infer secret bytes by watching how compression ratio changes as they vary bytes they control. Skipping compression here isn't an oversight; it's a considered trade of a little extra cookie size for closing off a side-channel.

Put together: `TempData["Message"] = "Saved!"` doesn't put a string in server memory that outlives the request. It queues up a value that, when the response goes out, gets serialized, encrypted, Base64Url-encoded, and shipped to the browser as a cookie (or several). The browser sends that cookie back automatically on its very next request. The framework reads it, decrypts it, and hands your GET handler back a dictionary that looks exactly like the one you wrote into — with none of that machinery visible from your code. It's genuinely a dictionary API sitting on top of genuinely a cookie mechanism, and both halves of that sentence are true at once.

**Why "it works locally, vanishes in production" so often means "too big."** A flash message string is tiny and never hits the ceiling. But TempData is sometimes reached for to carry more than a message — a whole object, a validation-error collection, a partially-filled form's worth of state — and that's where the ~4096-byte-per-cookie ceiling starts to matter. Chunking buys you some headroom across multiple cookies, but there's still a limit, and past it the write silently fails to round-trip the way you expect, or gets truncated in ways that are miserable to debug because nothing throws — the data is just gone or corrupted on the far side. If a flash message disappears intermittently and the only thing that changed is "I started stuffing more into TempData," suspect size before you suspect anything more exotic.

**`Peek` vs `Keep`: reading without destroying, versus destroying-then-un-destroying.** TempData's whole contract is built on a "read once, then gone" lifecycle: by default, the moment a key is read during a request, it's marked for deletion at the end of *that* request. This is what makes it self-cleaning — a flash message doesn't accumulate forever, it shows up once and vanishes. But two situations complicate "read once":

- Sometimes you want to look at a value without consuming it — check whether a message exists to decide how to render something, without committing to deleting it. `TempData.Peek(key)` does exactly that: it reads the value but does *not* mark it for deletion.
- Sometimes you read a value, display it, but the current request is itself going to redirect again (a GET that redirects further, or a page still mid-flow) and you need the value to survive *one more* hop beyond the one it was about to survive. `TempData.Keep(key)` (or the parameterless `TempData.Keep()` to preserve everything currently loaded) re-marks an already-read value as "don't delete after all," effectively resetting its one-hop clock.

The mental model: TempData is not "expires after N minutes," it's "expires after being read, unless you explicitly say otherwise." `Peek` avoids starting that clock. `Keep` stops a clock that already started.

**When cookies aren't the right home: the session provider.** Cookie-based TempData is the default, but it's a poor fit once the *data itself* is large, sensitive in a way you don't want round-tripping to the client twice per request cycle, or just conceptually "server-side working state" rather than "one message." ASP.NET Core lets you swap the provider with `.AddSessionStateTempDataProvider()`, which stores the actual TempData payload server-side (in whatever session store is configured) and leaves only a session identifier cookie on the client. Same `TempData[...]` API in your handlers — the read/write shape doesn't change — but the storage mechanics underneath do. This is a genuinely one-line switch in how the app is wired up, which is worth knowing precisely because it means "TempData is a cookie" is a statement about the *default*, not an inherent limitation of the abstraction.

Switching providers, though, inherits a separate and easy-to-miss consideration: **session's own cookie is not marked essential by default.** ASP.NET Core's cookie system distinguishes cookies the app needs to function from cookies that are optional conveniences, and a GDPR-style consent banner that lets a user opt out of "non-essential" cookies can turn the session cookie off entirely. If it's off, session-backed TempData has nowhere to persist between requests, and your flash messages (or whatever else you moved into session) quietly stop working for exactly the users who declined the consent prompt — which tends to be a subset you won't notice in casual testing.

**The real skill: knowing where a given fact belongs before you write a single line of storage code.** This rung's title mentions TempData, but the deeper lesson is the placement decision, because TempData is very frequently reached for by default when it's the wrong tool. A short checklist, in the order you should actually ask these questions:

1. **Does this need to be shareable, bookmarkable, or survive being opened in a new tab?** Then it belongs in the URL — a route value or query string parameter — not in TempData or session, both of which are tied to a single browser's cookie jar and vanish the moment someone copies a link to a colleague. This is covered in depth in [../url-as-state/_index.md](../../url-as-state/_index.md); the short version is that state a user would reasonably expect to reload, share, or navigate back to is state that belongs in the address bar.
2. **Is this a one-shot message meant to be seen exactly once, immediately after a redirect, and then forgotten?** That's TempData's actual job — a "Saved!" banner, a "Your item was added to the cart" confirmation, an error summary carried across a redirect-on-failure. If you find yourself needing the same value on a third or fourth subsequent request, TempData is the wrong shape; you're describing something longer-lived.
3. **Is this per-user working state you're genuinely fine losing** — an in-progress multi-step wizard's answers so far, a shopping cart before checkout, a UI preference for this visit — where losing it on session expiry, server restart, or a declined cookie consent is an acceptable, recoverable annoyance rather than data loss? That's session state.
4. **Does this need to survive indefinitely, across devices, regardless of cookies, sessions, or server restarts?** Then it's not "state" in the sense this rung is about at all — it's data, and it belongs in a database row like everything else your app persists.

Getting this placement decision right the first time is what separates "we had a small caching bug" from "we lost every user's cart when we redeployed" or "a user shared a link and it opened to the wrong content because it depended on cookie-based state that never traveled with the URL."

```mermaid
sequenceDiagram
    participant Browser
    participant PostHandler as POST handler
    participant Cookie as Response cookie (TempData)
    participant GetHandler as GET handler

    Browser->>PostHandler: POST /Orders/Create (form data)
    PostHandler->>PostHandler: save the order
    PostHandler->>Cookie: TempData["Message"] = "Order saved"
    PostHandler-->>Browser: 302 redirect to /Orders/Details/482
    Note over Browser,Cookie: encrypted, Base64Url TempData cookie<br/>rides along with the redirect response

    Browser->>GetHandler: GET /Orders/Details/482<br/>(cookie sent automatically)
    GetHandler->>Cookie: TempData["Message"] read (Peek or default read)
    GetHandler-->>Browser: render page, "Order saved" banner shown

    Browser->>GetHandler: user hits refresh — GET again
    GetHandler->>Cookie: TempData["Message"] already consumed, gone
    GetHandler-->>Browser: render page, no banner this time
```

That last exchange in the diagram is the entire point of "read once": the first GET consumed the message, so the second GET — even though it's identical from the browser's point of view, a plain safe-to-repeat GET — no longer has anything to show. That's correct, intended behavior, not a bug, and it's the reason a flash message that "disappeared after I refreshed" is usually not a defect report at all.

The state-placement decision, laid out as a single flow so you can walk a real piece of data through it before writing any storage code:

```mermaid
flowchart TD
    S["I have a piece of state<br/>to carry forward"] --> Q1{"Should it be shareable /<br/>bookmarkable / survive a new tab?"}
    Q1 -->|Yes| URL["Put it in the URL<br/>(route value or query string)"]
    Q1 -->|No| Q2{"Is it a one-shot message<br/>meant to be seen exactly once,<br/>right after a redirect?"}
    Q2 -->|Yes| TD["TempData<br/>(default: encrypted cookie, read-once)"]
    Q2 -->|No| Q3{"Is it per-user working state<br/>you're OK losing<br/>(cart, wizard progress, prefs)?"}
    Q3 -->|Yes| SESS["Session state<br/>(server-side store, session-id cookie)"]
    Q3 -->|No| Q4{"Does it need to survive<br/>indefinitely, across devices<br/>and restarts?"}
    Q4 -->|Yes| DB["A database row"]
    Q4 -->|"Still unsure"| Q1
```

## The workflow (copy this)

1. Identify the flow: a handler that does a write (create, update, delete) via POST. Confirm it currently returns a rendered view directly — if so, that's the double-submission bug waiting to happen.
2. Change the success path to end with `RedirectToPage(...)` (Razor Pages) or `RedirectToAction(...)` (MVC) targeting a GET handler/action, rather than returning `Page()`/`View()` directly. Confirm the failure path (validation errors) still returns `Page()`/`View(model)` — PRG applies to the *success* path; redisplaying a form with errors on the same POST is normal and correct, covered back in L04.
3. Before issuing the redirect, set the one-shot value: `TempData["Message"] = "..."` (or a small, short-lived payload — not an object graph you'll need again later).
4. In the GET handler/action the redirect targets, read it back: `TempData["Message"]` for a normal read-once consume, or `TempData.Peek("Message")` if you need to check it without spending it.
5. If the value needs to survive one more hop beyond the immediate landing page (say, that GET itself redirects again), call `TempData.Keep("Message")` (or `TempData.Keep()`) before that request ends, to prevent it being cleared.
6. Render the value in the view — typically an `[TempData]`-attributed property on the PageModel/controller, or a direct dictionary read, wrapped in a conditional so the UI only shows the banner when a message is actually present.
7. Stress-test the size assumption: if the payload is anything beyond a short string, estimate its size after serialization and ask whether it's approaching the roughly 4096-byte-per-cookie ceiling. If it is, or if the data is sensitive enough that round-tripping it through the client twice gives you pause, switch providers with `.AddSessionStateTempDataProvider()` instead of trying to shrink the payload further.
8. If you switched to the session provider, confirm the session cookie is actually available for the users you care about — check whether it's marked essential, and what happens to the feature if a user declines non-essential cookies.
9. Run through the state-placement checklist (URL → TempData → session → database) for every other piece of state on the page, not just the flash message, and write down which bucket each one landed in. This is the artifact below.

## Produce the artifact

Take a real (or realistic) form-with-a-list flow — creating an item and landing on a page that lists it, which is close to the most common shape in any CRUD app. Implement the full loop and prove you understand its edges:

- A POST handler that saves something, sets a one-shot `TempData` message, and redirects to a GET.
- The GET handler that reads the message back and renders it conditionally.
- Deliberately overflow TempData: stuff something large into it (a big string, or a serialized object well past a few kilobytes) instead of the short message, and observe what actually happens — does it throw, truncate, or silently fail to round-trip? Write down what you saw.
- Switch that same flow to `.AddSessionStateTempDataProvider()` and confirm the large payload now behaves correctly, while noting that the API in your handler code (`TempData[...]`) did not need to change.
- Finally, re-solve the *original* small-message version of this flow without TempData at all — for instance, by carrying a `?saved=true` query string through the redirect and reading it as a route/query value in the GET handler. Write one sentence on why this alternative is or isn't a good permanent replacement for TempData in this specific case (hint: think about what happens if the URL gets bookmarked or shared with the flag still in it).

That last step is the real test. If you can only solve the flash-message problem with TempData, you've learned an API. If you can solve it three different ways and explain which one is right for which situation, you've learned the actual lesson this rung is teaching.

## Pitfalls

- **Rendering a view directly from a POST handler on the success path.** This is the root cause PRG exists to eliminate. If a POST's success path ends in `Page()`/`View()` instead of a redirect, a refresh resubmits the form, and "I clicked Save once but got two records" is the bug report you'll eventually get.
- **Treating TempData like a general-purpose session replacement.** It's read-once by design. Storing something you intend to read on more than one subsequent request in plain `TempData[...]` (without deliberate `Keep` calls at every hop) means it silently disappears exactly one request later than you expected, and the failure looks like a bug in whatever code reads it, not in where you decided to store it.
- **Stuffing large objects into TempData and being surprised when it fails quietly.** The ~4096-byte-per-cookie ceiling (with chunking helping only so much) means large payloads don't round-trip reliably. There's rarely a loud exception pointing at the size — it just doesn't work, which sends people down debugging paths that have nothing to do with the actual cause.
- **Forgetting `Keep()` when a value needs to survive more than one hop.** If a GET handler reads a TempData value and then itself issues another redirect (a page that bounces further based on some condition), the value is marked for deletion the moment it was read — without an explicit `Keep()`, it won't be there on the hop after that, even though nothing about your code looks wrong at a glance.
- **Confusing `Peek` and a normal read.** A normal dictionary-style read of a TempData key consumes it (marks for deletion). If you need to inspect a value's presence in more than one place during the *same* request without prematurely marking it gone, use `Peek`, or read it once into a local variable and reuse the variable — don't read the same key from TempData twice expecting both reads to see it.
- **Switching to the session provider without checking essential-cookie configuration.** Session's cookie is not essential by default, and a consent banner can disable it for users who decline non-essential cookies. If you moved state into session assuming it always persists, verify that assumption against your app's actual cookie-consent configuration, because the failure mode (state silently not persisting for opted-out users) is easy to miss in your own testing if you've never declined the prompt yourself.
- **Reaching for TempData or session for state that should be in the URL.** A filter, a page number, a selected tab, a sort order — these are things a user reasonably expects to survive a bookmark, a shared link, or opening the page in a second tab. Cookie-backed state does none of that; it's tied to one browser's cookie jar, not to the URL the user is looking at. If sharing a link doesn't reproduce what the original user saw, that's usually a sign state that belonged in the URL ended up in TempData or session instead.
- **Assuming TempData is compressed like other cached data might be, and being confused by its relative size.** It's deliberately not compressed, to avoid mixing secret and attacker-influenced content under a compression oracle. A payload that "should" compress well and shrink won't — that's intentional, not a missed optimization to go fix.

## Terms used

- **POST-Redirect-GET (PRG)** — the pattern where a POST handler's success path ends by issuing a redirect to a GET endpoint rather than rendering a view directly, so that browser refresh re-runs a safe GET instead of resubmitting the POST.
- **`RedirectToPage`** — the Razor Pages navigation call (introduced in L02) that ends a handler by redirecting to another page, the mechanism that closes the loop in PRG for Razor Pages.
- **`RedirectToAction`** — the MVC equivalent of `RedirectToPage`, redirecting to an action (optionally on another controller) rather than a page.
- **`TempData`** — a dictionary-shaped API for carrying a value across exactly one redirect, backed by default by an encrypted cookie and read-once by design.
- **`CookieTempDataProvider`** — the default `TempData` storage mechanism: values are serialized, encrypted via `IDataProtector`, Base64Url-encoded, and written to one or more cookies, chunked if needed, with a practical ceiling around 4096 bytes per cookie.
- **`IDataProtector`** — ASP.NET Core's built-in data protection API, used here to encrypt the TempData cookie payload so it can't be read or tampered with by the client.
- **CRIME/BREACH** — a class of attack that infers secret content by observing how compression ratio changes as an attacker varies bytes they control; the reason TempData's cookie payload is deliberately left uncompressed.
- **`Peek`** — a `TempData` read that returns a value without marking it for deletion, letting you inspect it without spending its one-shot lifetime.
- **`Keep`** — a `TempData` call that re-marks an already-read (or about-to-expire) value as retained, extending its lifetime by one more hop; callable for a single key or with no arguments to retain everything currently loaded.
- **`.AddSessionStateTempDataProvider()`** — the configuration call that swaps `TempData`'s storage from cookie-based to session-based, keeping the same dictionary API while moving the actual payload server-side.
- **Session state** — server-side per-user storage keyed by a session-identifier cookie, suitable for working state you're willing to lose on expiry, restart, or a declined cookie-consent prompt.
- **Essential cookie** — a cookie the app has marked as required for baseline function, exempting it from being disabled by a non-essential-cookie consent opt-out; the session cookie is **not** essential by default.

## Going deeper

- URL-based state — when a value belongs in the address bar instead of TempData or session, and how to design routes and query strings around that — is covered in [../url-as-state/_index.md](../../url-as-state/_index.md).
- The form-and-validation loop that most commonly leads into a PRG redirect — binding, `ModelState.IsValid`, and the failure path that stays on the same POST — is covered in L03 and L04.
- The security layer sitting alongside this one — antiforgery tokens on the very forms that trigger these POSTs — is covered next, in L08.
- Session and cookie mechanics in more depth, including authentication cookies that coexist with the TempData and session cookies discussed here, are covered in [../web-auth/_index.md](../../web-auth/_index.md).
- The full architecture-and-judgment picture this rung feeds into — deciding, project-wide, where state of each kind is allowed to live — is covered in L10.
- ../concepts.md and ../rubric.md hold this guide's shared terminology and self-assessment checkpoints if you want to sanity-check your grasp of this lesson against the rest of the ladder.
