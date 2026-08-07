# Scripts: Pre-request and Post-response

> The unified Scripts tab, the pm.* surface, real assertions, request chaining, and the deprecated legacy APIs.

**Tier:** Novice  ·  **Lesson handle:** Build a three-request chain — create a resource, read it back, delete it — with real `pm.test`/`pm.expect` assertions on each step, an id extracted in a post-response script and consumed by the next request, and `pm.execution.setNextRequest()` skipping the delete when the create failed. Open the console and confirm zero deprecation warnings.

---

## Intuition

Think of a single request as a package being shipped. Up to now you've been the person filling the box and reading the tracking slip after it arrives — a human doing manual work at both ends. A **script** is what happens when you replace yourself with a machine at each end of that shipment: one machine that runs *before the box leaves the building* — checking the label is right, stamping today's date on it, sealing it — and a second machine that runs *after the box arrives* — scanning the barcode, weighing it, comparing what's inside against a packing list, and flagging anything wrong instead of you eyeballing it.

That's the whole idea. A **pre-request script** runs immediately before Postman sends the request. A **post-response script** runs immediately after the response comes back. Both are small pieces of JavaScript, and both have access to a special set of objects and helpers — collectively called `pm` — that let them read the request, read the response, read and write variables, make assertions, and even decide what happens next. This is the exact moment a Postman collection stops being "a set of bookmarks I click through and read with my eyes" and becomes something that can tell you, automatically, pass or fail.

And just like the shipping analogy, scripts aren't limited to one box on one shipping dock. You can attach a pre-request or post-response script to a single **request**, to a **folder** (which then runs for every request inside that folder), or to the **collection itself** (which runs for every request in the whole collection). It's the same two machines, just placed at different points in the supply chain — one at the loading dock for a single item, one at the end of the conveyor belt for an entire section of the warehouse, one at the front gate for everything that leaves the building at all.

## What's actually happening

### One tab, two moments, three places to attach it

Every request, folder, and the collection all have a single tab called **Scripts**. Inside that tab is a sidebar with two options: **Pre-request** and **Post-response**. That's it — that's the whole surface. If you've used Postman before and remember a separate "Tests" tab sitting apart from "Pre-request Script," that arrangement no longer exists. As of Postman v11, the two were merged into this one Scripts tab, and the section that used to be its own tab called "Tests" is now the **Post-response** section of Scripts. This isn't cosmetic trivia — if you go looking for a "Tests" tab in the current UI you will not find one, because it isn't there. Say and think "post-response script," not "test tab" or "the Tests tab." A huge amount of tutorial content online (and a huge amount of muscle memory in people who learned Postman years ago) still uses the old name, and that mismatch is exactly the kind of thing that makes someone competent look lost in front of the actual application.

The pre-request script runs before Postman builds and sends the request — this is your chance to set a variable that the request URL, headers, or body will reference, compute a timestamp, sign something, or fetch a fresh token via a side call. The post-response script runs after Postman receives the response — this is where you make assertions about what came back, and where you extract values (an id, a token, a next-page cursor) to feed forward into the *next* request in the collection.

### The `pm` object: what you actually reach for

Everything a script does goes through the global `pm` object. You don't need to memorize an exhaustive API surface to be productive — you need a working vocabulary of the pieces that show up constantly:

- **`pm.request`** — the request that is about to be sent (in a pre-request script) or that was sent (in a post-response script). You can read its URL, headers, body, and method, and in a pre-request script you can modify it before it goes out.
- **`pm.response`** — only available in a post-response script. The status code, headers, body, and response time of what came back.
- **`pm.test(name, fn)`** — registers a named assertion. Postman runs the function you pass, and if it throws, that test is recorded as a **failure**; if it doesn't throw, it's a **pass**. This is what turns "I looked at the response and it seemed fine" into an actual pass/fail record you can point to.
- **`pm.expect()`** — the assertion library used *inside* a `pm.test` callback, in the Chai style: `pm.expect(pm.response.code).to.equal(200)`, `pm.expect(jsonData.id).to.be.a('string')`, and so on. `pm.test` without `pm.expect()` inside it can still "pass" even when nothing was actually checked — the combination of the two is what gives you a real assertion, not just a label.
- **`pm.environment`**, **`pm.collectionVariables`**, **`pm.globals`** — read and write variables at each of those scopes (`.get(name)`, `.set(name, value)`, `.unset(name)`), the same scopes covered in the previous lesson on the resolution chain. A post-response script extracting an id and stashing it for the next request almost always writes to one of these.
- **`pm.variables`** — a read-only convenience that resolves a variable name through the whole scope chain without you having to know or care which scope it actually lives in. Useful for *reading* a value when you don't need to know its source; use the scope-specific objects when you're *writing*, so you know exactly where the value is going.
- **`pm.iterationData`** — the row of data for the current iteration when the request is run through the Collection Runner with a CSV or JSON data file (the subject of a later lesson). `pm.iterationData.get('columnName')` reads a value that came from the data file for this particular run.
- **`pm.sendRequest()`** — fires an additional HTTP call from inside a script, separate from the request the script is attached to. This is the tool for a "side call" — go fetch a fresh OAuth token before the main request goes out, or clean something up after the main request's response comes back — without cluttering the collection with an extra visible request the reader has to mentally skip over.
- **`pm.execution`** — the flow-control surface, covered in detail below.
- **`pm.info`** — metadata about the current run: the request's name, the current iteration number, the total number of iterations. Handy when a script's behavior should differ on the first iteration versus later ones, or when a log line needs to say *which* request it came from.
- **`pm.response.to.have.jsonSchema()`** — an assertion that checks the response body's shape against a JSON Schema, not just individual fields one at a time. This is worth knowing exists now, but it's substantial enough — schema strictness, `required`, `additionalProperties`, the Ajv-versus-tv4 question — that it gets its own full treatment later in this ladder. For this lesson, treat it as a name you recognize, not a tool you need to wield yet.

### Flow control: deciding what runs next

Because scripts and collections are inherently ordered, Postman gives you a way to change that order programmatically rather than always running top-to-bottom. Two tools:

- **`pm.execution.setNextRequest(requestNameOrId)`** — called from inside a script, this tells the Collection Runner (or a chained manual run) which request to execute next, overriding the default "just go to the next one in order." Pass a request's name (or `null` to stop the run entirely) and that's where execution jumps.
- **`pm.execution.skipRequest()`** — called from a *pre-request* script, this cancels the request that's about to be sent and moves on, without it ever going out on the wire. This is the tool for "don't even attempt the delete if the create never produced an id to delete."

Both exist specifically because a chain of requests is rarely a straight, unconditional line. A create that failed shouldn't be followed by a delete for an id that was never made. A response that already contains everything you need shouldn't be followed by three more polling requests. Flow control is what makes a collection behave like a real conditional script rather than a fixed slideshow.

```mermaid
sequenceDiagram
    autonumber
    participant Col as Collection pre-request script
    participant Fld as Folder pre-request script
    participant Req as Request pre-request script
    participant Wire as Request sent on the wire
    participant Resp as Response received
    participant ReqP as Request post-response script
    participant FldP as Folder post-response script
    participant ColP as Collection post-response script

    Col->>Col: runs first, broadest scope
    Col->>Fld: hand off
    Fld->>Fld: runs next, folder scope
    Fld->>Req: hand off
    Req->>Req: runs last before send, request scope
    Req->>Wire: request goes out
    Wire->>Resp: response comes back
    Resp->>ReqP: request's own post-response script runs first
    ReqP->>FldP: hand off
    FldP->>FldP: folder post-response script runs next
    FldP->>ColP: hand off
    ColP->>ColP: collection post-response script runs last, broadest scope
```

The ordering to hold onto: on the way **in**, scripts run broadest-to-narrowest — collection, then folder, then request — right up until the request is actually sent. On the way **out**, it's the mirror image — request, then folder, then collection — after the response lands. That symmetry matters when you're debugging: a variable a collection-level pre-request script sets is visible to the folder and request scripts that run after it, because it ran first; a collection-level post-response script sees whatever the request-level post-response script already set, because that one ran first on the way out.

### The deprecated legacy APIs — and why they still show up everywhere

Three pieces of the old sandbox API are **deprecated** and will emit a **console deprecation warning** when used, even though they still technically execute:

- **`postman.setNextRequest(requestName)`** — the old flow-control call, from before `pm.execution` existed. Replace it with **`pm.execution.setNextRequest(requestName)`**.
- **`postman.setEnvironmentVariable(key, value)`** — the old way to write an environment variable. Replace it with **`pm.environment.set(key, value)`**.
- **The bare `tests[]` array** — an old convention where you'd assign to a global `tests` object (`tests["status is 200"] = responseCode.code === 200;`) instead of calling a function. Replace it with **`pm.test(name, fn)`** plus `pm.expect()` inside it.

The reason to actually care about this, beyond "the newer name is nicer," is that these three are *exactly* the calls you will find in years of accumulated blog posts, Stack Overflow answers, and internal team wikis, because they predate the current API and nobody has gone back to update most of that writing. Copy one of those examples into a script today and it will still run — Postman hasn't removed the old calls — but it will also print a deprecation warning to the console every time it executes, and it teaches the wrong muscle memory to anyone reading the script after you. Treat a deprecation warning in the console the same way you'd treat a compiler warning: it runs today, and it is a signal that you copied from a source that hasn't been updated, not a signal you can ignore forever.

```mermaid
flowchart TD
    A["postman.setNextRequest(name)<br/>legacy, emits console warning"] --> A1["pm.execution.setNextRequest(name)"]
    B["postman.setEnvironmentVariable(key, value)<br/>legacy, emits console warning"] --> B1["pm.environment.set(key, value)"]
    C["bare tests[] array<br/>tests['label'] = condition<br/>legacy, emits console warning"] --> C1["pm.test('label', function() {<br/>  pm.expect(condition).to.be.true<br/>})"]

    style A fill:#f2dede
    style B fill:#f2dede
    style C fill:#f2dede
    style A1 fill:#dff0d8
    style B1 fill:#dff0d8
    style C1 fill:#dff0d8
```

## The workflow (copy this)

Use this any time you're wiring scripts onto a chain of requests.

**1. Decide where the script belongs — request, folder, or collection.**
A check or a variable that's true for exactly one request goes on that request. A check or setup step that should apply to every request in a resource's folder goes on the folder. Something true for the whole collection (a global "did I even get a 2xx" sanity check, an auth setup) goes on the collection. Don't put collection-wide logic on one request just because that's the request you were looking at when you wrote it.

**2. In the pre-request script, set up what the request needs before it goes out.**
Compute a value, generate a dynamic id, or call `pm.sendRequest()` for something the main request depends on (a fresh token). If this request should sometimes not run at all, that's `pm.execution.skipRequest()`, and it belongs here — pre-request, not post-response, because by post-response the request has already gone out.

**3. In the post-response script, assert first, extract second.**
Write `pm.test()` blocks with real `pm.expect()` assertions against `pm.response` — status code, and at least one meaningful body field, not just "it responded." Then, separately, pull out whatever the *next* request needs (an id, a token, a cursor) and write it to `pm.environment` or `pm.collectionVariables` with `.set()`.

**4. Decide flow control based on what you just asserted, not on hope.**
If the thing you needed didn't come back — the create failed, the id is missing — call `pm.execution.setNextRequest()` to jump past the request that depends on it, or rely on `pm.execution.skipRequest()` in that next request's own pre-request script to bail out itself. Either is legitimate; pick whichever keeps the logic closest to the request it protects.

**5. Open the console and read every line.**
Confirm your `pm.test` results show what you expect, confirm the variable you set is the value you expect, and confirm there are **zero** deprecation warnings. If you see one, you used a legacy call — find it and replace it with its modern equivalent from the table above.

**6. Never use `postman.setNextRequest`, `postman.setEnvironmentVariable`, or bare `tests[]`.**
If you're pasting a script from an old tutorial and it uses one of these, translate it to the current API before you save it, not after you notice the warning.

## Produce the artifact

The lesson handle is: build a three-request chain — create, read, delete — with real assertions, an extracted id, and conditional flow control that skips the delete when the create failed.

### Step 1 — Create, with an assertion and an extracted id

Request: `POST` to a resource endpoint, body containing whatever the API needs to create something. Post-response script:

```js
pm.test("create returned 201", function () {
    pm.expect(pm.response.code).to.equal(201);
});

const body = pm.response.json();

pm.test("response has an id", function () {
    pm.expect(body).to.have.property("id");
});

if (pm.response.code === 201 && body.id) {
    pm.collectionVariables.set("createdId", body.id);
} else {
    pm.collectionVariables.unset("createdId");
}
```

Notice the assertion runs regardless of outcome — you want to know it failed, not just silently fall through — and the id is only stashed when the create actually succeeded. Clearing the variable on failure (rather than leaving a stale id from a previous run sitting there) is what makes the next step's conditional logic trustworthy.

### Step 2 — Read, using the stashed id

Request: `GET` to the same resource endpoint with `{{createdId}}` in the URL path. Pre-request script:

```js
if (!pm.collectionVariables.get("createdId")) {
    pm.execution.skipRequest();
}
```

This is `skipRequest()` doing its job — if the create never produced an id, there's nothing to read, and this request cancels itself before it goes out rather than sending a request to a broken URL and generating a confusing failure.

Post-response script:

```js
pm.test("read returned 200", function () {
    pm.expect(pm.response.code).to.equal(200);
});

const body = pm.response.json();

pm.test("read returned the same id", function () {
    pm.expect(body.id).to.equal(pm.collectionVariables.get("createdId"));
});
```

### Step 3 — Delete, only if the earlier steps succeeded

Request: `DELETE` to the same resource endpoint with `{{createdId}}` in the URL path. Post-response script on the **read** request (step 2) is where the conditional jump belongs, since that's the last point before delete where you know whether things are still on track:

```js
if (!pm.collectionVariables.get("createdId")) {
    pm.execution.setNextRequest(null); // stop the run, nothing to delete
}
```

And the delete request's own post-response script confirms cleanup and clears the variable so a rerun starts clean:

```js
pm.test("delete returned 204", function () {
    pm.expect(pm.response.code).to.equal(204);
});

pm.collectionVariables.unset("createdId");
```

### Step 4 — Verify in the console

Run the chain (manually, request by request, or through the runner). Open the **console**. Confirm: three sets of `pm.test` results, all passing on a healthy run; the `createdId` variable populated after create and cleared after delete; and **no deprecation warnings** anywhere in the log. Then break it on purpose — point the create request at a URL that will fail — and confirm the read request skips itself and the run stops cleanly instead of chasing a nonexistent id through two more requests.

## Pitfalls

**1. Calling it "the Tests tab" and then not being able to find it.**
The Scripts tab has a Pre-request section and a Post-response section — there is no separate top-level Tests tab in the current UI. If a teammate says "put that in the Tests tab," they mean the Post-response section of Scripts.

*Fix:* say "post-response script." It's not a style preference — it's the only name that maps onto what's actually on screen.

**2. Writing `pm.test()` with no `pm.expect()` inside it, so it always "passes."**
`pm.test("status is 200", function () { pm.response.code; })` runs, throws nothing, and reports a pass — regardless of what the status code actually was, because nothing inside the function throws when the expectation is wrong. It reads as a real check and isn't one.

*Fix:* every `pm.test` body should contain at least one `pm.expect(...)` (or an equivalent assertion) that actually throws on failure. If you're not calling `pm.expect`, ask what would make this test fail — if the answer is "nothing," it's not a test yet.

**3. Extracting a value before confirming the response is what you think it is.**
`const id = pm.response.json().id;` on a response that came back as a 500 with an error body either throws (no `id` property) or, worse, silently produces `undefined`, which then flows into every downstream request as the literal string `"undefined"`.

*Fix:* assert the status code and shape *before* extracting. Order matters — the code in "Produce the artifact" above checks `pm.response.code === 201 && body.id` before ever writing the variable.

**4. Pasting a legacy script from an old tutorial without translating it.**
`postman.setEnvironmentVariable()`, `postman.setNextRequest()`, and bare `tests[]` all still run — which is exactly why they're dangerous to copy uncritically. They work today, warn quietly in the console, and teach the next person who reads the script the wrong current API.

*Fix:* whenever you're about to paste in a script from an external source, scan it for `postman.` (as opposed to `pm.`) and a bare `tests[...]` assignment, and translate both before saving.

**5. Putting flow control in the wrong script.**
`skipRequest()` only makes sense in a **pre-request** script — by post-response, the request has already gone out, so there's nothing left to skip. `setNextRequest()` works in either, but putting it in a pre-request script means you're deciding "what comes after me" before you even know how *this* request went, which is usually not the decision you actually want to make.

*Fix:* default to deciding "should the next thing happen" in the post-response script, once you know how this request actually went; reserve pre-request `skipRequest()` for "should *this* request happen at all," decided from state set by something earlier.

**6. Forgetting that a collection-level script runs for every request, including ones it shouldn't touch.**
A collection-level post-response script that asserts "every response has field X" will fail loudly and confusingly on a request whose response legitimately doesn't have field X — a health-check endpoint, an error-simulation request you added for a different purpose.

*Fix:* keep collection-level scripts to genuinely universal checks (a baseline "did we even get a response," a shared auth-refresh step) and put anything resource-specific at the folder or request level where it belongs.

## Terms used

- **Scripts tab** — the single tab, present on requests, folders, and the collection, containing the Pre-request and Post-response sections. Replaces the old separate Pre-request Script and Tests tabs as of Postman v11.
- **Pre-request script** — JavaScript that runs immediately before a request is sent; can modify the outgoing request, set up variables, make a side call, or cancel the request entirely.
- **Post-response script** — JavaScript that runs immediately after a response is received; this is the current name for what used to be called "Tests." Used for assertions and for extracting values for later requests.
- **`pm`** — the global object scripts use to reach the request, the response, variables, assertions, flow control, and run metadata.
- **`pm.test(name, fn)`** — registers a named pass/fail check; the check fails only if something inside `fn` throws.
- **`pm.expect()`** — the Chai-style assertion function used inside a `pm.test` callback to actually produce a throw on a failed condition.
- **`pm.request` / `pm.response`** — the objects representing the outgoing request and the received response, respectively (`pm.response` is only available post-response).
- **`pm.environment` / `pm.collectionVariables` / `pm.globals` / `pm.variables`** — the scope-specific objects for reading and writing variables, plus a read-only scope-agnostic resolver (`pm.variables`).
- **`pm.iterationData`** — the current row of data when running under the Collection Runner with a data file.
- **`pm.sendRequest()`** — fires an additional HTTP call from within a script, separate from the script's own attached request.
- **`pm.execution.setNextRequest(name)`** — overrides which request runs next in a chained or runner-driven execution; pass `null` to stop the run.
- **`pm.execution.skipRequest()`** — called from a pre-request script to cancel the request it's attached to before it's sent.
- **`pm.info`** — run metadata: current request name, iteration number, total iterations.
- **`pm.response.to.have.jsonSchema()`** — an assertion that checks a response body against a JSON Schema; covered in depth later in this ladder.
- **Legacy sandbox APIs** — `postman.setNextRequest()`, `postman.setEnvironmentVariable()`, and the bare `tests[]` array. Still execute, but are deprecated and emit console warnings; replaced by `pm.execution.setNextRequest()`, `pm.environment.set()`, and `pm.test()` respectively.
- **Console** — Postman's log of the actual sent request, actual received response, and every `console.log` and deprecation warning a script produced; the tool for confirming a script did what you think it did.

## Going deeper

### Before moving to L05

Do the full create/read/delete exercise from "Produce the artifact" against a real API you have write access to (or a scratch endpoint meant for testing), not a hypothetical. Deliberately break the create step — point it at a bad URL, or send an invalid body — and confirm the read step's `skipRequest()` actually fires and the chain stops cleanly rather than limping forward with a broken id. Then deliberately paste in one of the three deprecated legacy calls, run the chain again, and read the exact deprecation warning the console prints. Recognizing that warning on sight, and knowing immediately which modern call replaces it, is most of what separates "I can write a Postman script" from "I can maintain one someone else wrote five years ago."

### Bridging to L05

Everything in this lesson assumed you already had a valid credential sitting in a variable somewhere, ready for a header to reference. It didn't ask how that credential got there in the first place, or what happens when it expires mid-chain. That's the gap L05 closes: Postman's built-in auth helpers, the OAuth 2.0 grant types they support, and — critically — where those helpers quietly stop working for you, which is exactly the kind of failure this lesson's assertions and flow control are equipped to catch once you know to look for it.
