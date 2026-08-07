# Razor Pages, MVC & MVVM: Tools

> The instrument panel for a framework that renders once and forgets — the instruments that tell you what actually left the server, what actually came back, and what the framework decided while you weren't watching.

Server-rendered ASP.NET Core has a peculiar debugging shape. There is no component tree to inspect, no client store to log, no reconciliation to trace — the server builds one HTML string and hands it over. That sounds like it should make debugging *easier*, and in one sense it does: there is only one runtime, one place state can live, one request/response cycle to reason about. But it also means the framework's decisions — which handler ran, whether the model bound, whether a cookie got chunked, whether a filter short-circuited — happen entirely on a machine you are not looking at, and the only evidence that survives is what shows up on the wire or in the DOM. The instruments on this page are how a working engineer makes those decisions visible instead of guessing at them from symptoms.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Network panel** (Fetch/XHR + Doc filters, cookies sub-tab) | "What did the browser actually send, and what came back — body, status, headers, cookies?" | Model-binding mismatches, antiforgery 400s, PRG redirects, TempData round-trips |
| **View Page Source** (rendered HTML, not the DOM inspector) | "What HTML did the server actually emit — `name` attributes, encoding, hidden fields?" | "Why is this null" binding bugs, `Html.Raw` encoding surprises, a missing antiforgery token |
| **Cookie inspector** (Application tab) | "What's actually inside this cookie, and how big is it?" | TempData overflow, session-essential questions, auth cookie shape |
| **Hot Reload / `dotnet watch`** | "Did my change take effect without losing where I was in the app?" | The whole dev loop, [Rung 1](./lessons/L01-razor-syntax-and-the-render-model.md) onward |
| **Debugger + a watch on `ModelState`** | "Why did validation pass or fail for *this exact* request?" | [Rung 3](./lessons/L03-model-binding-and-the-form-round-trip.md) and [Rung 4](./lessons/L04-validation-modelstate-and-dataannotations.md) rule mixes, cross-field validators |
| **`WebApplicationFactory` test client** | "Does the whole pipeline — routing, filters, antiforgery, DI — actually work end to end?" | [Rung 10](./lessons/L10-architecture-testing-and-evolution.md) regression-proofing, CI |
| **"Disable JavaScript" toggle** | "Does this still work with zero client script?" | Proving server-side [validation](./lessons/L04-validation-modelstate-and-dataannotations.md) and [PRG](./lessons/L07-state-tempdata-and-post-redirect-get.md) are real, not JS-dependent |

---

## Core tools, deeply

### The Network panel (the wire truth)

**What it is.** The browser devtools' request inspector, filtered to Doc (page navigations) and Fetch/XHR. For a server-rendered app the "Doc" requests matter as much as XHR does — a form POST is a full-page navigation, not an API call, so the request/response pair you need is often sitting under the filter people forget to check. Open a request and you see the exact form-encoded body that left the browser, the response status, every response header, and — in the cookies sub-tab — every `Set-Cookie` the server sent back.

**Power move.** When a form "does nothing" on submit, open Network *before* you touch a single breakpoint and look at three things in order: did a request go out at all (if not, it's a client-side wiring problem, not a server one); what status came back (a bare **400** with no body is almost always a missing or mismatched antiforgery token — see [Rung 8](./lessons/L08-antiforgery-and-auth-integration.md)); and did the response carry a `Set-Cookie` for TempData or the auth cookie, confirming the server-side half of the story actually ran. This one panel answers "is this a client bug or a server bug" faster than any log statement, because it shows you the contract exactly as both sides experienced it — no interpretation layer in between.

**Blind spot.** It shows you the request and response *as bytes*. It has no idea what your handler was thinking, why `ModelState` came back invalid, or which filter in the pipeline produced that redirect. A 400 tells you *that* the antiforgery check failed; it will not tell you *which* of the three antiforgery filters ([Rung 8](./lessons/L08-antiforgery-and-auth-integration.md)) is responsible, or that you applied one globally by mistake. For that you need the debugger or the source.

### View Page Source (the rendered-HTML honesty check)

**What it is.** Not the DOM inspector — the actual "View Page Source" (or equivalent) that shows the raw HTML text the server sent, before the browser parses and normalizes it into a live DOM. For a framework whose entire output is "one HTML string," this is the single most direct instrument available: it is *literally* what the render step produced.

**Power move.** Model binding fails silently — a null property is not an exception, it's just null — and the fastest way to explain a silent binding failure is to read the `name` attribute the tag helper actually generated and compare it to what the binder expects. `asp-for="Address.City"` should produce `name="Address.City"`; if a form was built by hand, or a loop index got tangled, the generated name silently drifts from the binder's expectation and the value lands nowhere. Reading the source is also how you catch an encoding surprise the other direction: if a value you expected to render as markup shows up as literal `&lt;script&gt;` text, that's the framework's default encoding working correctly — and if you ever see *unescaped* markup you didn't intend, that's `Html.Raw` (or an `IHtmlContent`) somewhere upstream, and View Source is where you'll actually see the raw tag sitting in the response instead of guessing at it from rendered behavior.

**Blind spot.** It shows you the *output*, not the *decision*. It can't tell you why a partial rendered empty, whether a view component's own query failed silently, or which layout section actually got filled — only what the combined result looks like as text. And because it captures a single response, it says nothing about a redirect chain: you get the source for the page you landed on, not the page that sent you there.

### The cookie inspector (the state that looks like a dictionary but isn't)

**What it is.** The Application tab's cookie table — name, value, size, expiry, and flags (`HttpOnly`, `Secure`, `SameSite`) for every cookie the site has set.

**Power move.** `TempData`'s default provider is cookie-based, encrypted, Base64Url-encoded, and chunked at a practical ceiling of a few thousand bytes per cookie ([Rung 7](./lessons/L07-state-tempdata-and-post-redirect-get.md)). "My flash message works locally and disappears in production" is almost always a size problem, and the cookie inspector proves it in seconds: put a large object in `TempData`, redirect, and watch whether the cookie is present, how many chunks it split into, and whether it survived the round trip. The same table settles the session question from that same rung — session cookies are **not** marked essential by default, so if a consent banner is turned off in your test environment, look here first: no session cookie means no session state, and every "my session data vanished" report starts with this exact table.

**Blind spot.** It shows you that a cookie exists and roughly how big it is — it cannot decrypt the payload or tell you which key inside a chunked `TempData` value is missing. It's a presence-and-size check, not a content inspector; for content you still need to `Peek` or `Keep` the value in code and put it on a breakpoint.

### Hot Reload and `dotnet watch` (the dev loop that keeps state)

**What it is.** .NET's ability to apply most code and Razor markup edits into a running process without a full restart, driven either through an IDE or via the `dotnet watch` CLI command, which also handles the file-watching and rebuild-and-relaunch cycle when a change can't be hot-applied.

**Power move.** The instinct that costs the most time in this framework is restarting the app to see a markup tweak. Hot Reload exists specifically so you don't lose your place — the form you half-filled, the page you navigated three clicks deep to reach — while iterating on a Razor block or a small method body. The disciplined habit is to leave it running and treat a full restart as a *signal*: if a change that should hot-apply instead forces a restart, that's useful information about the boundary of what the tool can patch (structural changes, new members in some cases), not just friction to route around.

**Blind spot.** It is a *development* convenience with a real production cousin trap: Razor **runtime** compilation is a different, obsolete feature (flagged `ASPDEPR003` as of .NET 10) that some older guidance confuses with Hot Reload, and reaching for it actively *disables* Hot Reload rather than complementing it. Hot Reload also cannot tell you anything about behavior under load, real request timing, or how the app behaves in the actual hosting environment — it is purely an inner-loop speed tool.

### The debugger with a watch on `ModelState` (the validation X-ray)

**What it is.** A breakpoint inside the handler or action, with a watch expression over `ModelState` — specifically, iterating its entries for the keys that carry errors and what those errors say.

**Power move.** Validation bugs are almost always a mismatch between what you *expect* ran and what actually did, and `ModelState` is where that gets settled definitively. Break right after the model binds, before your `if (!ModelState.IsValid)` check, and read the collection directly: which key is invalid, what error message is attached, and — critically — whether a key you never expected to see (because you thought a field was optional, or a non-nullable reference type quietly became implicitly required) shows up at all. This is the fastest way to distinguish "the DataAnnotations attribute is wrong" from "the client-side rule and the server-side rule disagree" from "a cross-field `IValidatableObject` check fired when it shouldn't have" — three different bugs that look identical from the browser.

**Blind spot.** It only shows you the state *at the breakpoint*, for *this one request*. It won't tell you whether the client-side jQuery Unobtrusive Validation would have caught the same problem, or whether a dynamically injected form even carries the `data-val-*` attributes needed for that layer to run at all — those are DOM-and-source questions, not server-state questions. And a breakpoint you forget to remove is a production incident waiting to happen; this instrument is strictly a local one.

### The `WebApplicationFactory` test client (the pipeline, proven, not assumed)

**What it is.** An in-memory host that boots the *real* application — real routing, real filters, real DI, real antiforgery — and hands you an `HttpClient` to drive it with, as covered at [Rung 10](./lessons/L10-architecture-testing-and-evolution.md).

**Power move.** The characteristic first failure with this tool is a 400 on a POST because the test client didn't carry an antiforgery token — and that failure is the *point*, not an annoyance to suppress. Solving it properly (GET the page, scrape the token out of the response body, POST it back) proves your test actually exercises the same trust boundary a real browser does, rather than testing a hollowed-out version of your app that happens to compile. Once that pattern exists, it becomes the tool you reach for whenever you need to prove a whole flow — form load, bind, validate, redirect, land — survives a refactor, because it is exercising the actual pipeline instead of a stand-in for it.

**Blind spot.** It runs in-process, against an in-memory server — it will not catch anything that only shows up over a real network (timeouts, header size limits, actual TLS behavior), and it will not catch client-side JavaScript failures because there is no browser involved at all. It proves the *server* pipeline is correct; it says nothing about what a real browser does with the HTML that pipeline produced.

### The "Disable JavaScript" toggle (the boundary check)

**What it is.** A one-click devtools setting that stops the browser from executing any script on the page — no jQuery Unobtrusive Validation, no fetch calls, nothing.

**Power move.** This is less a debugging tool than a *proof* tool, and it is the cheapest way to settle the single most important framing claim in this whole guide: client-side validation is a UX convenience, server-side is the boundary. Flip it off, resubmit every form on the page, and watch what still holds. A form that silently accepts bad data with JS disabled means the server-side check doesn't actually exist — it means the DataAnnotations or `ModelState.AddModelError` call you thought was there either isn't, or is gated behind something that only runs client-side. The same toggle proves PRG is real: with JS off, does the POST still redirect and land on a fresh GET, or was the "smooth" experience secretly depending on a fetch call intercepting the navigation?

**Blind spot.** It's binary and blunt — it proves the *floor* (nothing works without JS still protects you) but says nothing about the *degraded* experience in between: a slow connection, a script that errors out halfway, a validation library that loaded but never got initialized on a dynamically injected form. Passing this check is necessary, not sufficient, for a form that behaves well under real-world JS conditions.

---

## Choosing under pressure

```mermaid
flowchart TD
    S["Something's wrong with a page or form"] --> Q1{"Did a request<br/>leave the browser?"}
    Q1 -->|"Don't know"| NET["Network panel first"]
    Q1 -->|"No request went out"| CLIENT["Client-side wiring bug —<br/>not a server-framework problem"]
    NET --> Q2{"What came back?"}
    Q2 -->|"400, no body"| ANTI["Antiforgery mismatch —<br/>check the three filters, Rung 8"]
    Q2 -->|"200/302 but wrong content"| SRC["View Page Source —<br/>read the actual name attrs / HTML"]
    Q2 -->|"302 but state didn't survive"| COOKIE["Cookie inspector —<br/>TempData size / session essential"]
    SRC --> Q3{"Binding or validation wrong?"}
    Q3 -->|"Binding"| NAMES["Compare rendered name= to<br/>the property path you expect"]
    Q3 -->|"Validation"| MS["Debugger + watch on ModelState"]
    MS --> Q4{"Client and server disagree?"}
    Q4 -->|"Yes"| JSOFF["Disable JavaScript,<br/>resubmit — find the real boundary"]
    Q4 -->|"No, just wrong rule"| FIX["Fix the attribute /<br/>IValidatableObject check"]
```

**"The form submitted but nothing happened."** Network panel first, Doc filter included — confirm a request actually left, then read the status. A bare 400 is almost always antiforgery; anything else, move to View Source on the response.

**"A property is null that shouldn't be."** View Page Source before the debugger. Read the `name` attribute the tag helper actually emitted and compare it character-for-character to the property path. Model binding fails silently — the source is where the mismatch is visible, not the breakpoint.

**"My flash message / session value disappeared."** Cookie inspector before you touch code. Is the cookie there at all, and how big — `TempData` has a real per-cookie ceiling, and session cookies aren't essential by default. This is a presence-and-size question the inspector answers directly.

**"Validation passed when it shouldn't have (or the reverse)."** Debugger with a watch on `ModelState`, breakpointed right after binding. Read exactly which keys carry errors before you touch the `if (!ModelState.IsValid)` line — then flip off JavaScript and resubmit to find out whether the server check you're reading even exists independent of the client one.

**"It worked in my manual test but broke after a refactor."** This is what the `WebApplicationFactory` client is for, not a debugging session — write the test once, including a real antiforgery round-trip, and let it catch the next regression before a person has to.

---

## Setup that pays rent

The instinct that saves the most time in this framework is refusing to let "just add a `Console.WriteLine`" become the default. Wire these before the fire:

- **Keep Hot Reload / `dotnet watch` running by default.** The cost of a cold restart isn't just wall-clock time — it's losing the exact form state or navigation depth that reproduced the bug in the first place.
- **Get comfortable with View Page Source as a reflex, not a last resort.** For a framework whose whole output is one HTML string, reading that string is almost never the wrong first move for a rendering or binding question, and it's faster than attaching a debugger for most of them.
- **Write the antiforgery-token-scraping test helper once**, early, for `WebApplicationFactory`. Every integration test after that gets a real POST through a real trust boundary for free, instead of every test author rediscovering the 400 independently.
- **Do the JavaScript-disabled pass as a matter of course before calling a form done**, not only when something's already suspected — it's the cheapest way to catch a validation rule that only exists on the client, and it never gets cheaper than "before it ships."
- **Check the cookie inspector's size column whenever `TempData` carries anything non-trivial**, before it ships, not after a support ticket about a vanishing flash message in production where local testing never approached the ceiling.
- **Treat a `400` with no body as antiforgery until proven otherwise.** It's a distinctive enough signature that naming it on sight, rather than rediscovering it fresh each time, is a genuine time save across a team.

Mount these before the incident and debugging becomes reading a small number of authoritative sources in the right order. Skip them, and every bug report starts with reconstructing information the framework already handed you on the wire.

## See also

- [Concepts (the route up)](./concepts.md) — the 10 rungs these tools serve
- [Rubric](./rubric.md) — rate yourself, then decide which instrument to sharpen next
- [Dictionary](./dictionary.md) — every term these tools surface, defined
- [Rung 8: Antiforgery and Auth Integration](./lessons/L08-antiforgery-and-auth-integration.md) — the filter distinctions behind every 400 these tools catch
- [Rung 7: State, TempData, and PRG](./lessons/L07-state-tempdata-and-post-redirect-get.md) — the cookie mechanics the inspector is reading
- [../owasp-top-10/_index.md](../owasp-top-10/_index.md) — the wider security context behind the antiforgery and encoding checks these tools perform
