# Razor Pages & MVC: Debugging at Staff Level

> How server-rendered ASP.NET Core breaks — a failure taxonomy organized around where in the request→render pipeline the fault sits, the triage order, the bisection moves that localize a fault fast, the genuinely hard bugs, the false trails, and when to stop root-causing and stabilize.

Server-rendered debugging has a distinctive shape that trips up people coming from SPA work. There is no client store to inspect, no component tree to diff, no "just look at React DevTools." There is exactly **one HTML string**, produced once, by a pipeline with a fixed number of stations — routing, model binding, validation, filters, the view engine — and then the server forgets everything. That's a gift and a trap at once. The gift: the search space is a straight line, not a graph, so you can walk it station by station. The trap: because the server forgets, most of the interesting bugs are about a value that *should* have crossed a boundary and silently didn't — a form field that didn't bind, a message that didn't survive a redirect, a token that didn't get echoed back. Nothing throws. The page just renders slightly wrong, and you're left staring at HTML wondering which of five invisible stations ate your data.

This page is the playbook for finding that station fast.

---

## How this layer fails

Almost every bug in this framework belongs to one of a small number of families, and each family has a distinct *feel* once you've seen it a few times. Naming the family before you open a file cuts the search space before you've read a line of code.

- **The silent non-bind.** A form posts, the handler runs, nothing throws, and a property is just `null` or `0` or an empty list. Model binding is convention-driven — it matches HTML `name` attributes to C# property paths — and a convention violated produces no error, only a mismatch. See [model binding](./lessons/L03-model-binding-and-the-form-round-trip.md).

- **The wrong-verb bind.** A value that should have bound didn't, because the property relies on `[BindProperty]` and the request was a GET — which the framework deliberately does not bind by default, as an overposting mitigation. The fix (`SupportsGet = true`) is one flag away, but until you know the default exists, this looks like a broken binder.

- **The route that resolves to the wrong file, or no file.** File-system routing in Razor Pages, and view-discovery-by-convention in MVC, both walk a folder hierarchy looking for a best match. A page moved into a subfolder, a partial with a name collision one level up, or an area routed without its `area` route value — all produce a 404 or, worse, a *different* view than the one you meant, with no error at all.

- **The antiforgery 400.** A form posted via `fetch` or a hand-rolled AJAX call gets a flat 400 with no obvious cause, because `FormTagHelper` silently injects the antiforgery hidden field into every rendered `<form method="post">` and your JavaScript-built request never carried it. See [antiforgery](./lessons/L08-antiforgery-and-auth-integration.md).

- **The state that didn't survive the hop.** `TempData` disappearing when it "should" be there — usually one of three causes: it was already read once and nobody called `Keep()`; the payload was too large for the cookie ceiling; or the app is on the session-backed provider and the session cookie was never marked essential, so a consent decline killed it. See [PRG and TempData](./lessons/L07-state-tempdata-and-post-redirect-get.md).

- **The validation that disagrees with itself.** Client-side validation says a form is fine; the server rejects it — or the reverse. Usually a `[Remote]` rule that only runs client-side, a non-nullable reference-type property that's implicitly `[Required]` server-side but not client-side, or a dynamically-injected form whose `data-val-*` attributes were never parsed by jQuery Unobtrusive Validation. See [validation](./lessons/L04-validation-modelstate-and-dataannotations.md).

- **The composition fragment that can't see what it needs.** A partial rendered with the wrong (or no) model because partials don't fetch their own data — they only render what's handed to them. A view component that silently renders empty because its injected dependency returned nothing and nobody checked. See [composition](./lessons/L05-layouts-partials-view-components-tag-helpers.md).

- **The filter that ran on the wrong thing, or didn't run at all.** A global `[ValidateAntiForgeryToken]` that blocks every GET. A page filter that doesn't fire because the convention that should have applied it targets a folder the page isn't actually in. Cross-cutting logic that lives in a filter is invisible at the call site, which is exactly what makes its absence or misfire hard to spot by reading the action.

- **The double life of Pages and Controllers in one app.** A route that could be satisfied by either a Razor Page or a controller action, with one shadowing the other depending on registration order or route specificity — usually surfacing as "I changed the controller and nothing happened" when a page was actually answering the request.

- **The island contract break.** A JS-mounted component or an embedded Razor component whose data contract silently drifted from what the server actually renders into the page — a JSON payload shape that changed, a `data-` attribute that got renamed on one side only. Nothing in the C# build catches this, because the contract crosses a language boundary with no shared compiler.

---

## The triage sequence

The first ten minutes have an order, and the order exists because each step eliminates a whole family above for close to zero cost.

**First: read the actual HTTP round-trip, not the rendered page.** Open the network tab and look at the real request — method, URL, form body or headers — and the real response — status code, and if it's an error, the actual response body. A 400 versus a 200-with-wrong-content versus a 404 are three completely different families (antiforgery/model-state, silent non-bind, and routing, respectively), and you can tell which one you're in before reading a single line of server code. This step alone rules out two-thirds of the taxonomy above.

**Second: confirm which file actually handled the request.** For Razor Pages, that means confirming which `.cshtml` file matched the route (and that it actually starts with `@page` — see below). For MVC, confirm which controller and action matched, and which view was selected. This sounds trivial until you've spent twenty minutes editing a handler that was never being invoked, because a page one folder over with a more specific route template was answering first. Add a throwaway log line or a breakpoint at the very top of the suspected handler and confirm it fires *before* debugging anything inside it.

**Third: read the model, not the markup.** Once you know the right handler ran, inspect what it actually received — the bound parameters or `[BindProperty]` values, `ModelState.IsValid` and its error dictionary, `TempData`'s contents. This is the server-rendered equivalent of "read the state before the pixels": if the model going into the view is already wrong, the bug is upstream (binding, validation, TempData) and the Razor markup is a faithful, boring mirror of a bad input. If the model is right and the rendered HTML is still wrong, the bug is in the view itself — a Razor conditional, a tag helper, a partial that isn't receiving what you think it is.

**Fourth, only if the failure crosses a redirect:** trace the *two* requests, not one. PRG bugs are two-request bugs by definition — the POST and the GET that follows it — and looking at only the POST's response (a 302, uninformative on its own) or only the GET's rendered HTML (which doesn't tell you what didn't survive the hop) each show half the picture. Read both: what `TempData` held right before the redirect was sent, and what `TempData` held right when the GET handler ran.

The through-line: HTTP-level facts before code, code path identity before code behavior, model before markup, both sides of a redirect before either alone. Each step is chosen because it's the cheapest way to eliminate the largest remaining branch.

---

## Localizing the fault

The search space here is genuinely small and linear — request → routing → binding → validation → filters → handler body → view → response — which makes bisection unusually effective. Cut wherever is cheapest for the symptom in front of you.

- **Bisect on pipeline stage with a raw request.** Strip the problem down to `curl`/Postman with a hand-built body and no antiforgery token, no JavaScript, no browser quirks. If the server-side behavior reproduces identically, the bug lives entirely server-side (routing, binding, validation, view) and you can stop suspecting the client. If it *doesn't* reproduce, the difference between your raw request and the browser's request — a header, a hidden field, a cookie — **is** the bug, and you've just localized it to "something the browser was adding that you weren't."

- **Bisect a non-bind with the rendered `name` attribute.** For a property that came back null, view-source the rendered form and read the actual `name="..."` attribute the browser is about to submit. Compare it character-for-character against the C# property path. Model binding matches by name, not by intent — `Address.City` binding to a property path that's actually `Address.CityName` fails with zero fanfare. This one comparison resolves the majority of silent non-binds without touching a debugger.

- **Bisect routing with the endpoint, not the URL.** If a request seems to reach the "wrong" code, don't guess from the URL — ask the framework what it thinks matched (log or break at the top of every candidate handler, or inspect route diagnostics if available). File-system routing and attribute routing can both produce a match you didn't expect, and the fix is always upstream of the handler body, which is why editing the handler body first wastes the most time here.

- **Bisect ModelState from the validation failure backward.** If a POST bounces back with no visible reason, don't scan every property by eye — enumerate `ModelState` and read which key(s) hold errors, including keys for properties the view doesn't currently render an error for. A validation failure on a field the user can't see is the single most common invisible blocker, exactly as it is in client-side form frameworks — the difference here is you're reading a server dictionary instead of a client store.

- **Bisect a TempData disappearance with the encrypted cookie itself.** For "the flash message is gone," check whether the TempData cookie was present in the POST's *response* headers at all. Present in the response but absent or unreadable in the next request's cookie jar → a client-side cookie problem (SameSite, secure flag over http, or a consent banner blocking non-essential cookies if you're on the session provider). Never present in the response in the first place → the write never happened, or the payload silently exceeded the size ceiling before it ever left the server.

- **Bisect the render itself by shrinking the view.** For "the page renders wrong" once you know the model is correct, comment out sections, partials, and view components one at a time (or render the raw model with `@Html.Raw(Json...)`-style inspection in a scratch view) until the wrong output disappears. Composition bugs — a partial getting a stale model, a view component's own DI query failing — hide well inside nested Razor, and shrinking the view is faster than reading it top to bottom.

```mermaid
flowchart TD
    S["Symptom: wrong or missing output"] --> Q1{"Is the HTTP response itself<br/>wrong (400/404/500)?"}
    Q1 -->|Yes, 400| ANTI["Antiforgery or ModelState —<br/>read the response body"]
    Q1 -->|Yes, 404| ROUTE["Routing / view discovery —<br/>confirm which file matched"]
    Q1 -->|"No — 200,<br/>but content is wrong"| Q2{"Is the model going into<br/>the view already wrong?"}
    Q2 -->|Yes| Q3{"Did the value cross<br/>a redirect boundary?"}
    Q3 -->|Yes| TD["TempData —<br/>check the response's<br/>Set-Cookie, then the next<br/>request's Cookie header"]
    Q3 -->|No| BIND["Model binding —<br/>diff the rendered name=<br/>attribute vs the C# property path"]
    Q2 -->|"No — model is right,<br/>markup is wrong"| VIEW["View/composition bug —<br/>shrink the Razor until<br/>the wrong output vanishes"]
```

---

## The genuinely hard bugs

**The property that's null for a reason nobody can see in the C# file.** A nested or collection-bound property comes back empty, and every line of the handler and the model class looks correct. The bug is never in the C# — it's in the rendered `name` attribute the `asp-for` tag helper generated, which encodes the exact binding path the framework will look for (`Items[2].Quantity`, `Address.City`). A refactor that renamed a property, a hand-written `name` attribute that doesn't match `asp-for`'s convention, or a loop variable that isn't actually driving the index in the generated names — any of these break binding while leaving the Razor and the C# both looking individually correct. Corner it by reading the actual rendered HTML, not the `.cshtml` source, because the tag helper's *output* is the real contract, and it can diverge from what the `.cshtml` "looks like it says" in ways that are easy to eyeball past.

**The antiforgery failure that only happens from one client.** Forms rendered by the framework "just work" because `FormTagHelper` injects the token automatically. The nightmare version of this bug is a *second* client — a mobile app, a different SPA, a background job replaying a captured request — that posts to the same endpoint without ever having rendered that form, and gets an unexplained 400 that the primary web UI never reproduces. It's hard because the fix that "obviously" works (disable the filter for that endpoint) reopens the CSRF hole for the browser-facing path too. Corner it by identifying the actual configured header name and field name for the antiforgery token, and by asking whether that caller even *should* be trusted the same way a same-origin browser form is — often the honest answer is that the non-browser client needs a different auth mechanism entirely, not a workaround on this one.

**The message that vanishes in production but never locally.** `TempData` behaves identically on your machine and in production for a small string — until someone starts putting more into it, or until production sits behind a load balancer where the request that reads `TempData` doesn't land on the same instance that wrote it (if the deployment relies on server affinity that staging doesn't need, or a data-protection key ring that isn't shared across instances, decryption of the cookie can fail invisibly). It's a nightmare because "restart and it comes back" is exactly the kind of transient-looking symptom that gets waved off as a fluke, twice, before someone finally checks payload size and the data-protection key configuration across instances.

**The view that renders — but it's the wrong view, and both are plausible.** In an app that mixes Razor Pages and MVC, or that has areas, two files can independently satisfy "the view for this request" — a `Pages/Store/Index.cshtml` and a `Views/Store/Index.cshtml` under different routing setups, or a partial name that exists both in the caller's folder and up the hierarchy in `Shared`. The rendered page looks entirely reasonable — it's real HTML from a real file in your project — which is exactly why nobody suspects it's the *wrong* real file. This is corner-able only by explicitly asking the framework which file it selected (log it, or temporarily put an obvious marker string in each candidate) rather than trusting that "the page looks about right" means the right file rendered it.

**The validation pass/fail that flips between client and server for one specific input.** Everything matches for ordinary inputs; one particular value — often something involving culture-sensitive parsing (decimals, dates), or a non-nullable reference-type property under `<Nullable>enable</Nullable>` — passes client-side and fails server-side, or the reverse. It's hard because the two validation paths (`data-val-*` attributes read by jQuery, and DataAnnotations evaluated server-side) are two independent implementations of "the same" rule, written in two different languages, and they only need to disagree on one edge case to produce a form the user swears "definitely passed" that the server rejects with no explanation the user can see. Corner it by testing the exact failing value against each side in isolation — submit it with JavaScript disabled to see the server's unfiltered verdict, and separately trigger just the client validator on that value — which tells you which of the two independent rule-sets is the one that's wrong (or non-nullable-by-default) without guessing.

---

## False trails

Symptoms here reliably point people at the wrong cause.

- **"The page didn't update" looks like a caching problem** but is very often the wrong handler or wrong view being selected — routing or view-discovery picked a different file than you're editing. Confirm which file actually ran before touching cache headers or output caching.

- **"My data is null" looks like a broken database query** but is overwhelmingly a model-binding naming mismatch on the way *in* — the property was never populated by the form post in the first place, so there was never valid data to query with. Check the rendered `name` attributes before you check the query.

- **"Validation isn't working" looks like a broken DataAnnotations attribute** but is very often a dynamically-injected form that was never handed to jQuery Unobtrusive Validation (`$.validator.unobtrusive.parse(form)` never called), or a `[Remote]` rule that only ever ran client-side and was assumed — wrongly — to also be enforced on the server. Disable JavaScript and resubmit; if the server rejects correctly, the rule is fine and the client wiring is what's actually broken.

- **"TempData isn't working" looks like a provider bug** but is usually one of: it was already read once this request cycle without `Keep()`, the payload silently exceeded the cookie size ceiling, or — if you're on the session provider — the session cookie isn't marked essential and a consent decline killed it. Check response headers for the actual `Set-Cookie` before suspecting the API.

- **"The form submission is a 400 with no message" looks like a server bug in the handler** but is almost always the antiforgery filter rejecting the request *before* the handler ever runs — which is exactly why adding logging inside the handler shows nothing: the handler was never reached. Check the response body and status first; a bare 400 that never touches your breakpoints is the antiforgery filter, not your code.

- **"Two pages don't share state" looks like a session-configuration problem** but is very often a state-placement mistake — something that should have been a route/query value (shareable, bookmarkable) got put in `TempData` or session (single-hop or single-browser) instead, so of course it doesn't survive a shared link or a second tab. The fix is moving the value, not reconfiguring the store.

- **"The filter isn't running" looks like a registration bug** but is often a convention (folder-based page filter, area-scoped route constraint) that simply doesn't apply to the specific file you're testing against, because the file lives one folder outside the convention's actual scope. Confirm the convention's real boundary before assuming the filter pipeline itself is broken.

---

## When to stop debugging

Root-causing is a luxury a live app doesn't always afford, and the calibration here is the same one that applies everywhere else: know when the priority shifts from *understanding* to *stopping the damage*.

**Mitigate first when the fault is a security control failing open.** A missing or misconfigured antiforgery check, an authorization gap surfaced through a page or controller that forgot its `[Authorize]`, or a `TempData`/session leak that's exposing one user's data to another — these are actively wrong on every request while you investigate. Disable the affected endpoint, or roll back to the last known-good deployment, before you spend the next hour understanding *why*. A security control failing open costs you more per minute than a root cause costs you in delay.

**Roll back first when the blast radius is wide and the culprit isn't obvious within the first few minutes.** A deployment that broke form submissions app-wide, or that's silently dropping TempData for a meaningful share of users, is better reverted to the last known-good build and reproduced calmly in a non-production environment than chased live. The five minutes a rollback costs you buys back a debuggable, low-stakes environment — which is worth far more than the head start of debugging in prod.

**Capture the actual request/response pair before you touch anything.** Both of the mitigations above destroy the evidence you'd want later — a rollback erases the exact deployed state that produced the bug, and disabling an endpoint stops the failing requests you needed to study. Before you act, save the raw request (method, headers, body) and raw response for at least one failing case, and note the exact timestamp. Antiforgery header names, the literal contents of a bound-wrong `name` attribute, and the presence or absence of a `Set-Cookie` header are exactly the kind of details that are trivial to check live and close to impossible to reconstruct from memory after the fact.

**Stop chasing an intermittent state-loss bug purely by staring at code, and reproduce it deliberately instead.** TempData-under-load-balancer and session-consent-banner bugs both share a shape: they're invisible on a single developer machine and real in production, which means "read the code harder" has a low ceiling. Once you've confirmed the request/response evidence, the productive move is building the adversarial condition on purpose — multiple instances without a shared key ring, a consent decline, a payload just over the size ceiling — rather than continuing to inspect a codebase that looks correct because, read in isolation, most of it is.

The staff move: contain what's actively wrong (security, data leakage, prod-wide breakage), preserve the raw evidence before the containment step erases it, then reproduce deliberately rather than reading harder. Root cause comes after the bleeding stops, not instead of stopping it.

## See also

- [Concepts](./concepts.md) — the ten rungs whose failure modes this catalogs
- [Tools](./tools.md) — the instruments this playbook puts to work
- [Dictionary](./dictionary.md) — every term used above, defined once
- [Rubric](./rubric.md) — score yourself against the ladder this debugging maps to
- [../owasp-top-10/_index.md](../owasp-top-10/_index.md) — CSRF and the encoding defaults behind the antiforgery and validation failure families
- [../url-as-state/_index.md](../url-as-state/_index.md) — the state-placement failures behind "two pages don't share state"
- [../web-auth/_index.md](../web-auth/_index.md) — cookie, session, and auth mechanics underneath the TempData and consent-banner bugs
- [../integration-e2e-testing/_index.md](../integration-e2e-testing/_index.md) — catching these families in `WebApplicationFactory` tests before they reach production
