# Collections as the Unit of Work

> Collections, folders, ordering, examples and descriptions as the artifact everything else attaches to.

**Tier:** Beginner  ·  **Lesson handle:** Take a scratch pile of saved requests and restructure it into one collection with resource-based folders, a description on the collection and on every folder, and at least one saved example per request. Then write two sentences naming what this collection is for — surface documentation or scenario testing — and delete anything that doesn't serve that purpose.

---

## Intuition

A single saved request is a sticky note. It is useful for exactly as long as you remember why you wrote it, and useless the moment someone else opens it, or you open it again in six months.

A **collection** is the filing cabinet, the labeled folders inside it, and the cover memo taped to the front explaining what the cabinet is for. It is not a bigger pile of sticky notes — it is a different kind of object. A pile of requests has no order, no explanation, and no way to hand it to a teammate and have them understand it without asking you questions. A collection has all three, deliberately.

Think about the difference between a junk drawer and a toolbox. The junk drawer accumulates whatever you dropped in it, in whatever order you dropped it. You can find things in your own junk drawer because you remember dropping them there. Nobody else can. A toolbox is organized by what the tools are *for* — sockets in one tray, sorted by size; screwdrivers in another, sorted by type — and a stranger who has never seen your garage can open it and find the 10mm socket in four seconds. The organization is the value. The tools themselves are the same tools either way.

This is the shift Postman wants you to make on day one, even though the app lets you postpone it indefinitely: stop treating "Save" as the finish line. A saved request that lives loose in your sidebar is still a junk drawer with one item in it. The unit of work — the thing you actually build, maintain, share, run, and eventually retire — is the collection. Everything this guide teaches after this lesson (variables, scripts, auth, the runner, mocks, CI) is something you attach *to* a collection, not something that exists on its own. Learn the collection well now, and every later rung has somewhere real to live. Skip this rung, and every later rung is decoration on top of a junk drawer.

---

## What's actually happening

### A collection is a container, not a list

Structurally, a Postman collection is a tree. At the top is the collection itself, which can carry its own settings: a description, collection-level variables, collection-level auth (inherited by everything inside unless overridden), and collection-level scripts that run before or after every request in the tree. Below that are **folders**, which can nest inside other folders, and which can carry their own description, their own auth override, and their own folder-level scripts. Below folders are **requests** — the actual method-plus-URL-plus-body objects from the previous lesson — each of which can carry its own auth, its own scripts, and one or more **saved examples**.

That nesting is not cosmetic. Auth set at the collection level flows down to every folder and request that doesn't explicitly override it. A folder-level pre-request script runs before every request in that folder, in addition to whatever script the individual request has. This is the mechanism, not a metaphor: when you set OAuth once on the collection in Rung 5, it is *this* inheritance tree that makes "set it once, it works everywhere" literally true, rather than something you configured 40 separate times.

```mermaid
flowchart TD
    C["Collection<br/>description, variables,<br/>auth, pre/post scripts"] --> F1["Folder: Orders<br/>description, auth override,<br/>folder scripts"]
    C --> F2["Folder: Customers<br/>description, auth override,<br/>folder scripts"]
    F1 --> R1["Request: POST /orders<br/>auth, scripts, headers, body"]
    F1 --> R2["Request: GET /orders/:id<br/>auth, scripts, headers"]
    F1 --> R3["Request: DELETE /orders/:id<br/>auth, scripts"]
    R1 --> E1["Saved example:<br/>201 Created response"]
    R1 --> E2["Saved example:<br/>422 Validation error"]
    R2 --> E3["Saved example:<br/>200 OK response"]
    F2 --> R4["Request: GET /customers/:id"]
```

Every level in that tree can carry a description written in Markdown. Postman renders it, so a collection's description page and each folder's description page function as documentation someone can actually read — not a comment nobody opens, an actual page.

### Why folder structure should mirror the resource, not your workflow-of-the-week

The most durable way to organize a collection that documents an API is by **resource** — one folder per noun the API exposes (Orders, Customers, Payments), with the verbs (create, read, update, delete, list) as the requests inside that folder. This mirrors how the API itself is shaped, which means the collection stays legible as the API grows, and it means a new teammate can guess where a request lives before they've opened the tool: "I need to look up a customer" points them at the Customers folder without anyone telling them.

The alternative — folders named after a workflow you were debugging last Tuesday, like "Repro Bug 4021" or "Demo for Sales" — is fine for a one-off, but it does not scale, and it does not age well. A resource-shaped collection is still legible a year later because the resources haven't gone anywhere. A workflow-shaped collection describes a moment, and moments end.

### Order within a folder is not cosmetic — the runner reads it

This is the fact that trips people up because nothing in the interface shouts it at you: **requests execute top to bottom within a folder, in the order they appear in the sidebar, when you run that folder or the whole collection through the Collection Runner** (Rung 7). Drag-and-drop reordering in the sidebar is not tidying — it is authoring the sequence a machine will later execute unattended.

This matters the moment any request depends on state a previous request created. A "create order" request that a later "get order" request depends on has to come first in the list, or a headless run of that folder will fail the get before the create ever ran. You will build request chains properly with scripts in Rung 4 and run them as a suite in Rung 7, but the ordering decision is made right here, at collection-build time, by where you drop the request in the tree.

### Descriptions are documentation, not notes to yourself

Every description field — collection, folder, request — accepts Markdown and Postman renders it as formatted text wherever that description is displayed: in the collection's documentation view, in a shared workspace, in a published doc if you generate one. Write descriptions as if a stranger with no context is going to read them, because eventually one will. A good request description says what the endpoint does, what happens on success, and what the notable failure modes are — not "test req, ignore."

The habit that pays off: write the description *when you save the request*, not later. "Later" for documentation almost never comes.

### Examples are documentation now and infrastructure later

A **saved example** is a request paired with a specific captured response — you send a request, get a response back, and explicitly save that pair onto the request as an example. Examples do double duty, and both duties matter:

First, right now, an example is documentation with teeth. A description says "returns the created order." An example *shows* the actual JSON shape, the actual status code, the actual headers. Anyone reading the collection can see precisely what "success" and "failure" look like without having to run anything themselves.

Second, later — at Rung 9 — a saved example becomes the thing a **mock server** actually serves. Mock servers don't invent responses; they return your saved examples, matched against the incoming request's path, query, method, and status code. If you never save an example, there is nothing for a mock to return. This means examples are not an optional nicety you get around to eventually — if you know a mock server is in this collection's future, saving the right examples (success, and the meaningful failure cases) is deliberate work you do now, not an afterthought you do when someone asks for a mock.

Save examples on purpose: at minimum, the success case and the one or two failure cases someone downstream will actually need to simulate — not every response you ever happened to get back while poking at the API.

### The judgment: what is this collection *for*

Here is the distinction that determines whether a collection stays useful or turns into the thing nobody trusts.

An **API-surface collection** documents what the API *is*: every resource, every operation, with descriptions and examples, organized to mirror the API's own shape. Its job is to be read and referenced. Its lifetime is the lifetime of the API itself — it changes when the API changes, not when a sprint changes.

A **scenario-suite collection** encodes a specific behavior you want to verify: a signup flow, a checkout flow, a regression case for a bug that once shipped. Its requests are ordered because the scenario has a sequence — step 1, step 2, step 3 — and it usually carries assertions (Rung 4) that make it pass or fail. Its lifetime is the lifetime of the thing it verifies — it might be retired the day the feature it tests is retired, or the day the team decides that scenario is better expressed as a proper test in the codebase.

These are different artifacts because they answer different questions, get read by different people, and change on different schedules. "What can this API do" and "does this specific flow still work" are not the same question, and a folder trying to answer both ends up half-documenting and half-testing, badly at each.

```mermaid
flowchart TD
    Q["What is this collection for?"] --> A{"Am I describing<br/>what the API IS,<br/>or verifying a specific<br/>behavior happened?"}
    A -- "Describing the API's surface" --> S["API-surface collection"]
    S --> S1["Folders = resources<br/>(Orders, Customers, Payments)"]
    S --> S2["One folder per noun,<br/>CRUD requests inside"]
    S --> S3["Rich descriptions +<br/>examples for every case"]
    S --> S4["Order is by convention,<br/>not dependency"]
    S --> S5["Lifetime = the API's lifetime"]
    A -- "Verifying a scenario happened" --> T["Scenario-suite collection"]
    T --> T1["Folders = flows<br/>(Signup, Checkout, Regression-4021)"]
    T --> T2["Requests ordered by<br/>dependency — 1 creates<br/>what 2 reads"]
    T --> T3["Assertions (pm.test)<br/>drive pass/fail"]
    T --> T4["Examples optional,<br/>mainly for debugging a failure"]
    T --> T5["Lifetime = the scenario's lifetime<br/>retire it when the flow is retired"]
    S -.->|"do not merge these"| T
```

This is why the 300-request collection nobody trusts happens: someone starts an API-surface collection to document the endpoints, then someone else adds a "regression test" folder inside it, then someone adds a "demo flow" folder, then a "load test prep" folder, and eighteen months later the collection is simultaneously trying to be documentation, a test suite, and a scratchpad — and it fails at all three, because a reader can't tell which requests are safe reference material and which ones create and delete data, and a CI job can't tell which folder is meant to run unattended and which one was somebody's one-off debugging session. The fix is not a clever folder-naming scheme inside one giant collection. The fix is separate collections, each with one job, and the discipline to start a new one when the job changes.

---

## The workflow (copy this)

Work through these steps against a real (or realistic) scratch pile of saved requests. If you don't have one yet, use three or four requests against any API you're already calling — even three endpoints of a public API is enough to feel the shape of this.

### Step 1 — decide what the collection is for, in one sentence

Before you create anything, write the sentence. Two examples of the shape it should take:

> "This collection documents every endpoint the Orders API exposes, for anyone integrating against it."

> "This collection verifies that the checkout flow — cart, payment, confirmation — works end to end."

If you can't write that sentence in one breath, you don't know what you're building yet, and building it anyway is how you end up with the 300-request collection. Decide first.

### Step 2 — create the collection and write its description

Create a new collection. Name it after what it is, not after you or the date. In the collection's description field, paste (and lightly expand on) the one sentence from Step 1. This is the cover memo. Anyone who opens this collection cold should be able to read this description and know immediately whether they're in the right place.

### Step 3 — lay out resource-based folders (if this is a surface collection)

If Step 1 said "documents the API," create one folder per resource the API exposes. Name folders after the noun, not the verb: `Orders`, not `Get Orders`. If Step 1 said "verifies a scenario," create folders that represent stages or sub-flows of that scenario instead, and skip to Step 5 — ordering matters more than resource grouping for a scenario suite.

### Step 4 — write a description on every folder

For each folder, write one to three sentences: what this resource is, and anything a reader needs to know before touching it (e.g., "orders in `pending` status can be cancelled; orders in `shipped` status cannot"). This is where tribal knowledge stops being tribal.

### Step 5 — move requests in, and put them in the right order

Drag your scratch requests into the folders they belong to. Inside each folder, order the requests deliberately:

- For a surface collection, a sensible convention is create → read → update → delete → list, matching how someone would naturally explore the resource.
- For a scenario collection, the order **is** the scenario — request 1 has to run before request 2 if request 2 depends on state request 1 created. Get this right now; it saves you a debugging session at Rung 7.

### Step 6 — write a description on every request

One or two sentences: what this call does, and anything surprising about it (rate limits, required headers, side effects). If a request has a non-obvious failure mode, say so here.

### Step 7 — send each request, and deliberately save an example

For each request, send it, look at the real response, and save it as an example. Name the example for what it demonstrates — `201 Created`, not `Example 1`. If a request has a meaningful failure case you can trigger on demand (bad input, missing auth), send that too and save it as a second example. Do not save every response you happen to get; save the ones that will actually document or later mock the behavior someone needs.

### Step 8 — read it back as a stranger would

Close the collection. Reopen it. Read the collection description, then each folder description, then each request description and its examples, top to bottom, as if you'd never seen this API. Does it hang together? Could a new teammate use this without asking you anything? If not, that's the gap to fix — usually a missing description, not a missing request.

### Step 9 — apply the one-sentence test, and delete what fails it

Go back to your sentence from Step 1. For every folder and request in the collection, ask: does this serve that sentence? If you built a surface collection and somewhere in it there's a folder someone added for a one-off load test, take it out — it belongs in its own collection, or in k6 later. If you built a scenario collection and there's a request in it that's just exploratory poking that never made it into the actual flow, delete it. A collection that has shed everything that doesn't serve its purpose is a collection people trust; one that has kept everything "just in case" is the one nobody reads.

---

## Produce the artifact

Restructure your scratch pile into one properly built collection, following the workflow above: resource-based (or flow-based) folders, a description on the collection and on every folder, deliberate request ordering, a description on every request, and at least one saved example per request.

Then write two sentences, separate from the collection itself:

1. What this collection is for — surface documentation or scenario testing — in your own words, not copy-pasted from this lesson.
2. What you deleted (or would delete) because it didn't serve that purpose, and why.

Here is a skeleton for the second part. Fill it in, don't ship it verbatim:

---

**This collection is for:** ______

**I removed / would remove:** ______, because ______.

---

If you can't name anything you removed, look harder — a first-pass collection assembled from a scratch pile almost always has at least one request or folder that snuck in for a reason unrelated to the collection's actual purpose.

---

## Pitfalls

### Pitfall 1: One collection trying to be both API documentation and a test suite

**Symptom:** The collection has a `Docs` folder and a `Tests` folder side by side, or worse, documentation and test requests interleaved in the same folder. Nobody can tell by looking at a request whether it's safe reference material or something that creates and deletes real data.

**Fix:** Split it. Make an API-surface collection for documentation and a separate scenario-suite collection for the flow you're testing. They can share variables (Rung 3) without sharing a folder tree.

### Pitfall 2: Flat folders, or no folders at all

**Symptom:** Every request lives loose at the collection root, or in one giant "Requests" folder, sorted by whenever you happened to add them. Finding anything means scrolling and reading names.

**Fix:** Group by resource (or by flow, for a scenario collection) from the start. Retrofitting structure onto forty ungrouped requests is much more painful than starting with three folders and growing them.

### Pitfall 3: Assuming request order in the sidebar is just cosmetic

**Symptom:** A folder is run through the Collection Runner and requests fail because a "get" ran before the "create" it depends on — even though both requests work fine when you click them individually in whatever order you feel like.

**Fix:** Remember that the runner executes top to bottom as the requests are ordered in the sidebar. If B depends on state A creates, A must be above B. Reorder deliberately; don't rely on remembering to click them in the right order by hand.

### Pitfall 4: Descriptions that say nothing

**Symptom:** Every description field is empty, or filled with placeholder text like "test" or "req 1" that a past version of you typed just to get past a required-feeling field.

**Fix:** Write descriptions as if a stranger with zero context will read them next week — because eventually one will, and it might be you. State what the request does, what success looks like, and any surprising failure mode.

### Pitfall 5: Never saving an example, or saving every response indiscriminately

**Symptom:** Either the request has zero saved examples (so there's nothing to reference or later mock), or it has fifteen examples from every time you happened to hit "Save example," most of them near-duplicates.

**Fix:** Save examples deliberately: the success case, and the one or two failure cases someone will actually need to see or later mock. Delete examples that don't add information beyond one you already have.

### Pitfall 6: Naming folders after a workflow instead of a resource

**Symptom:** Folder names like `Sprint 14 stuff`, `Demo for client`, `Fix for bug 882`. Six months later nobody remembers what sprint 14 was, and the folder's contents are a mystery grab bag.

**Fix:** For a surface collection, name folders after the nouns the API exposes. For a scenario collection, name folders (or the collection itself) after the durable behavior being verified — `Checkout flow`, not `Demo for client`.

### Pitfall 7: Letting a collection grow past what its one sentence covers

**Symptom:** The collection has drifted — it started as "documents the Orders API" and now also contains a folder for a one-off data migration script and another for a colleague's exploratory poking at a different service entirely.

**Fix:** Reapply the one-sentence test periodically, not just at creation. If something in the collection no longer serves the sentence, move it to a collection where it does, or delete it. This is the single habit that prevents the unmaintainable 300-request collection.

---

## Terms used

**Collection**
The top-level container object in Postman: an ordered, folder-structured, documented set of requests that can carry its own variables, auth, and scripts, and that can be shared, versioned, run as a batch, mocked from, and executed in CI. The unit of work everything else in this guide attaches to.

**Folder**
A grouping node inside a collection. Can nest inside other folders. Can carry its own description, its own auth override (inherited from the collection unless overridden), and its own scripts that run for every request inside it.

**Request order**
The top-to-bottom sequence requests appear in within a folder or collection in the sidebar. The Collection Runner (Rung 7) executes requests in this order, which means reordering in the sidebar is an authoring action, not tidying.

**Description**
A Markdown-formatted text field available at the collection, folder, and request level. Postman renders it as documentation wherever the collection is viewed or shared.

**Saved example**
A captured request/response pair attached to a request. Functions as documentation of what a call actually returns, and is the exact thing a mock server (Rung 9) serves back when it receives a matching request. Must be saved deliberately — Postman does not save examples automatically just because you sent a request.

**API-surface collection**
A collection whose purpose is to document what an API's resources and operations are — organized by resource, with descriptions and examples covering the meaningful cases. Its lifetime tracks the API itself.

**Scenario-suite collection**
A collection whose purpose is to verify that a specific flow or behavior works, usually with ordered, dependent requests and assertions driving pass/fail. Its lifetime tracks the behavior it verifies, not the whole API.

**Inheritance (auth/scripts)**
The mechanism by which settings — most notably auth, but also pre/post scripts — set at the collection or folder level apply automatically to everything nested beneath, unless a lower level explicitly overrides them.

---

## Going deeper

### What to study next

**On this rung's mechanics:**
- Open a collection you already have (even a small one) and click through its collection-level settings. Find where auth, variables, and scripts live at that top level versus at the folder and request level — you'll use exactly this inheritance structure in Rung 5 when you set OAuth once and let it flow down.
- Look at the documentation view Postman generates from a collection's descriptions. Seeing your own descriptions rendered as a formatted page, rather than as plain text in an edit box, is usually what convinces people descriptions are worth writing well.
- If you have access to a collection someone else built, do the "read it back as a stranger" exercise from Step 8 on *their* collection. You will immediately feel which descriptions are load-bearing and which folders don't explain themselves — and you'll bring that same critical eye back to your own next collection.

**Useful variations to try:**
- Build one API-surface collection and one scenario-suite collection for the same API, side by side, and notice how differently they end up organized even though they're hitting the same endpoints. That felt difference is the judgment this lesson is trying to plant.
- Deliberately save a failure-case example (a 422, a 404) alongside a success example on one request. You'll use exactly this pair later when mock servers (Rung 9) need more than one response to switch between.

### Bridge to rung 3

Right now, your collection almost certainly has hardcoded values sitting in it — a base URL typed directly into every request, a token pasted into a header. That's fine for a first pass; it's what let you focus on structure. Rung 3 replaces every one of those hardcoded values with a variable, resolved from a layered scope chain, so the same collection you just built can run against dev, staging, or a teammate's machine without you editing a single request. The folders, ordering, descriptions, and examples you built here don't change — variables attach to the object you just made, they don't replace it.
