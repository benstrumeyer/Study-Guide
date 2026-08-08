# Lightning Web Components and the Legacy UI You Inherit

> LWC as the modern UI layer over Lightning Data Service and Apex, with Aura and Visualforce as maintained legacy.

**Tier:** Advanced  ·  **Lesson handle:** Build a small Lightning Web Component that reads a record two ways — once through a `@wire` adapter over Lightning Data Service with zero Apex, and once through an imperative `@AuraEnabled` Apex call — so you feel the difference between the path that inherits FLS and caching for free and the path that hands you rung 5's limits and rung 7's user-mode enforcement directly.

---

## Intuition

Picture a building with three generations of renovation still standing at once. The original wing was built in an older style — load-bearing, ornate, still fully occupied, still up to code, still getting its wiring inspected on schedule. A second wing was added later, lighter and more modern, also still occupied, also still maintained. The newest wing is built to current standards, using materials the rest of the construction industry recognizes on sight, and it's where all new tenants move in. Nobody is tearing down the first two wings. There's no demolition order. They're just not where you'd choose to build something new.

That's the Salesforce UI layer. **Visualforce** was the original wing — a server-rendered page framework from the era before the platform had a real component model. **Aura** was the second wing — Salesforce's first component framework, introduced to bring reusable, event-driven UI to the platform. **Lightning Web Components (LWC)** is the newest wing — built on the same standards every other web team already uses (native custom elements, ES modules, no proprietary templating language to learn from scratch), and it's where net-new work goes.

Here is the fact that trips people up, because a lot of what's floating around online says otherwise: **neither older wing has been condemned.** Aura has no announced end-of-life. Visualforce has no announced end-of-life either, and Summer '26 just added mandatory HTTPS enforcement to it — you do not spend engineering effort hardening the security posture of something you're about to demolish. You will land in orgs where all three wings are occupied simultaneously: a Visualforce page from 2014 that still runs a billing workflow nobody wants to touch, an Aura app that wraps a dashboard, and a fresh LWC that a team built last quarter. Your job is not to evict the tenants. It's to build the newest wing well and know how to walk into the older ones without breaking anything.

And within the new wing, there's a second intuition worth building early: an LWC talking to data is like a diner ordering off two different menus. One menu is the house special — you say "give me this record" and the kitchen (Lightning Data Service) hands it to you already checked for what you're allowed to see, already cached so the next table asking for the same dish doesn't wait, no chef consulted. The other menu is "ask the chef directly" — you get exactly what you ask for, cooked however you specify, but now you're standing in the kitchen, subject to how many burners are free (governor limits) and the health inspector checking every ingredient against what you personally are cleared to handle (user-mode enforcement). The house special is faster to build and safer by default. The chef's menu is where real logic lives. Most components need both, but you reach for the chef only when the house special can't make what you need.

---

## What's actually happening

### The LWC bundle: four files with one job each

An LWC is not a single file — it's a **bundle**, a folder whose name becomes the component's tag. A component folder named `recordViewer` contains, at minimum:

```
recordViewer/
  recordViewer.js          — the class: state, logic, lifecycle, wiring
  recordViewer.html         — the template: markup bound to the class's properties
  recordViewer.js-meta.xml  — configuration: API version, exposure, targets
```

Each file has exactly one job. The `.js` file is a JavaScript class extending `LightningElement` — it holds reactive properties and methods. The `.html` file is a template using Salesforce's expression syntax to bind those properties into markup and wire up event handlers. The `.js-meta.xml` file is metadata, not code — it tells the platform what API version this bundle targets, whether it's exposed to Lightning App Builder or Experience Builder, and which page types it can be dropped onto.

**The API version line matters more than it looks.** A bundle's `.js-meta.xml` declares:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>67.0</apiVersion>
    <isExposed>true</isExposed>
</LightningComponentBundle>
```

This is the same version-pinning idea from rung 1: your component only gets Summer '26 / API 67.0 features — the syntax and runtime behaviors that shipped this release — if this number says 67.0. A bundle left at an older version keeps behaving like an older version, on purpose, so a platform upgrade never silently changes your component underneath you.

### Reactive properties: three flavors, three purposes

LWC's reactivity is decorator-driven. Three decorators cover almost everything:

- **`@track`** marks a property whose *internal mutations* (pushing into an array, setting a nested object field) should re-render the template. For a plain reassignment (`this.count = 5`), LWC's own reactivity already catches it — `@track` exists for the deeper-mutation case.
- **`@api`** marks a property (or method) as **public** — the component's contract with whatever contains it. A parent component or the Lightning App Builder page sets `@api`-decorated properties from the outside. This is the component's input surface.
- **`@wire`** connects a property or function to a data source — a Lightning Data Service adapter or an Apex method — and re-invokes automatically when its reactive parameters change. This is covered in depth below; it's the backbone of the data story.

The mental model: `@api` is how data flows *in* from a parent or a page. `@track` is how you tell the framework about mutations it wouldn't otherwise notice. `@wire` is a standing subscription to a data source that keeps itself current.

### Lifecycle: the order things happen in

A component goes through a predictable sequence of lifecycle hooks, and knowing the order tells you where to put what:

1. **`constructor()`** — runs first, before the component is in the DOM. You cannot touch the DOM here, and you generally shouldn't touch `@api` properties yet either — they may not be set.
2. **`connectedCallback()`** — fires when the component is inserted into the DOM. This is where you kick off imperative Apex calls, subscribe to events, or do setup that depends on the component actually existing on the page.
3. **`render()`** — rarely overridden directly; it's the templating engine's own hook.
4. **`renderedCallback()`** — fires after every render, including re-renders. Useful for DOM measurements or third-party library initialization, but be careful — if you mutate reactive state unconditionally inside it, you can trigger a re-render loop.
5. **`disconnectedCallback()`** — fires when the component is removed from the DOM. This is where you unsubscribe from anything you subscribed to in `connectedCallback`, so you don't leak listeners.

`@wire` sits slightly outside this list — a wired adapter connects when the component connects and disconnects when it disconnects, automatically, without you writing the hook yourself.

### Composition: parent, child, and the one-way data flow

LWCs compose the way most component frameworks do: a parent template references a child component by its tag and passes data down through the child's `@api` properties.

```html
<!-- parent.html -->
<c-record-viewer record-id={selectedId}></c-record-viewer>
```

```js
// recordViewer.js — the child
import { LightningElement, api } from 'lwc';

export default class RecordViewer extends LightningElement {
    @api recordId; // set by the parent, hyphenated attribute -> camelCase property
}
```

Note the naming convention: a component folder `recordViewer` becomes the tag `c-record-viewer` (namespace, then kebab-case), and an `@api recordId` property becomes the HTML attribute `record-id`.

**Data flows down. Events flow up.** A child never reaches up and mutates a parent's state directly — that would make data flow untrackable in both directions at once. Instead, a child that needs to tell its parent something **dispatches a custom event**:

```js
// child: fire an event carrying a payload
this.dispatchEvent(new CustomEvent('recordselected', {
    detail: { recordId: this.recordId }
}));
```

```html
<!-- parent: listen for it -->
<c-record-viewer onrecordselected={handleRecordSelected}></c-record-viewer>
```

```js
// parent.js
handleRecordSelected(event) {
    this.selectedId = event.detail.recordId;
}
```

This one-way flow — props down, events up — is what keeps a tree of composed components debuggable. When something's wrong, you know to look either at what a parent passed down or at what event a child fired; you never have to wonder whether a child silently reached backward and changed something.

### The two data paths

This is the center of the lesson, and it's the same fork you've been building toward since rung 5 and rung 7.

**Path one: `@wire` over Lightning Data Service, no Apex at all.** LDS is the platform's client-side data layer — a shared, cached record store that every LWC on the page draws from. When you wire a component to a record:

```js
import { LightningElement, api, wire } from 'lwc';
import { getRecord, getFieldValue } from 'lightning/uiRecordApi';
import NAME_FIELD from '@salesforce/schema/Account.Name';

export default class AccountName extends LightningElement {
    @api recordId;

    @wire(getRecord, { recordId: '$recordId', fields: [NAME_FIELD] })
    account;

    get name() {
        return getFieldValue(this.account.data, NAME_FIELD);
    }
}
```

Two things happen for free here that you'd otherwise have to build yourself. First, **caching**: if another component on the same page also wires up this record, LDS serves it from the shared client-side cache rather than issuing a second round trip, and a write through LDS updates every wired consumer automatically. Second, **field-level security is enforced automatically** — LDS respects the running user's FLS the same way rung 7's user-mode Apex does, without you writing a single permission check. This is why LDS is the default choice for straightforward record read/write: less code, fewer round trips, and the security question is already answered.

The `$recordId` syntax matters — the `$` prefix tells `@wire` that `recordId` is a **reactive parameter**. When `this.recordId` changes, the wire re-fires automatically with the new value. Without the `$`, you'd be passing a static value that never updates.

**Path two: imperative Apex, when you need real logic.** The moment you need something LDS can't express — a cross-object aggregation, a calculation, a callout, anything with actual business logic — you call an Apex method exposed with `@AuraEnabled`:

```java
public with sharing class AccountController {
    @AuraEnabled(cacheable=true)
    public static List<Contact> getTopContacts(Id accountId) {
        return [SELECT Id, Name FROM Contact WHERE AccountId = :accountId WITH USER_MODE LIMIT 5];
    }
}
```

```js
import { LightningElement, api } from 'lwc';
import getTopContacts from '@salesforce/apex/AccountController.getTopContacts';

export default class TopContacts extends LightningElement {
    @api recordId;
    contacts;

    async connectedCallback() {
        try {
            this.contacts = await getTopContacts({ accountId: this.recordId });
        } catch (error) {
            // handle the error — the whole point of imperative is you own this
        }
    }
}
```

`@AuraEnabled` methods can also be **wired** instead of called imperatively (`@wire(getTopContacts, { accountId: '$recordId' })`), which gets you Lightning Message Service-style caching behavior for Apex results too — but the moment you're inside that Apex method, you are back in rung 5's territory (every SOQL query counts against the transaction's 100/200-query budget, every DML against the 150-statement ceiling) and rung 7's territory (this class, compiled at API 67.0 with no explicit sharing keyword, defaults to `with sharing`, and its SOQL should say `WITH USER_MODE` explicitly rather than relying on an implicit default you haven't verified). LDS handled FLS for you silently. Apex makes you handle it, and at 67.0 the platform enforces it whether you handled it correctly or not.

**`cacheable=true`** on an `@AuraEnabled` method is what makes it wireable and lets the platform cache its result client-side like an LDS call — but it also constrains the method to read-only work (no DML). Write operations are always imperative, never cacheable.

### v67 details worth pinning to the component

Two current-release facts belong in your working memory whenever you're touching a bundle today:

- **Lightning Web Security blocks the `data:` URI scheme.** If you're building an image preview, a generated thumbnail, or anything that used to embed content via a `data:` URI, that path is closed. Use `blob:` instead — construct a `Blob`, get an object URL via the browser's own URL API, and point your markup at that.
- **Apex gained triple-quoted (`'''`) multiline string literals and `String.template()` with `${named}` interpolation at API 67.0.** These land squarely in the imperative-Apex path — building a longer SOQL string, composing an error message for the component to display, templating something without string concatenation. They don't change anything about LDS or the wire path; they only matter once you're writing the `@AuraEnabled` method itself, and only if that method is compiled at 67.0 or later.

### The legacy you inherit: Aura and Visualforce, stated accurately

Two corrections that matter because a lot of secondhand material gets this wrong:

**Aura is not deprecated.** It has no announced end-of-life. Aura components can host LWCs inside them (an LWC can be a child of an Aura component; the reverse is not true — an LWC cannot directly contain an Aura component), which is how orgs incrementally adopt LWC without a rewrite: new work goes into an LWC embedded in the existing Aura shell, and the Aura container keeps running everything around it. All net-new platform investment is LWC-first, but that's a Salesforce roadmap choice, not a retirement notice.

**Visualforce is not deprecated either.** The proof is Summer '26 itself: it added **mandatory HTTPS enforcement for custom domains and Visualforce pages** — a security hardening change, which is the opposite of what happens to a framework being sunset. You will find Visualforce pages driving print layouts, PDF generation, and legacy workflows that nobody has had a reason to rebuild. Treat it the same way you treat Aura: maintained, interoperable, not where new work goes.

The judgment layer sits above both facts: before writing a custom LWC, check what **standard App Builder configuration** already does the job. Lightning App Builder record pages, standard list views, related lists, and **Dynamic Forms** (which lets admins place individual fields and control visibility declaratively, without a page layout or custom component) cover an enormous amount of what people reach for a custom component to build. The same discipline from rung 3 — code is the exception you justify, not the default — applies one layer up here: a custom LWC is the exception you justify against what App Builder and Dynamic Forms already give you for free.

```mermaid
flowchart TD
    REQ["UI requirement on a record page"] --> Q1{"Can Dynamic Forms or a<br/>standard App Builder component<br/>do this declaratively?"}
    Q1 -->|Yes| STD["Configure it — Dynamic Forms,<br/>standard/related list, App Builder"]
    Q1 -->|No| Q2{"Does an LWC need real logic<br/>or a custom layout?"}

    Q2 -->|No, just needs a record field| LDS["LWC + @wire over<br/>Lightning Data Service"]
    Q2 -->|"Yes, cross-object logic,<br/>callouts, calculations"| APEX["LWC + imperative<br/>@AuraEnabled Apex call"]

    Q3{"Is this touching an existing<br/>Aura app or Visualforce page?"} 
    APEX --> Q3
    LDS --> Q3
    Q3 -->|"Yes, existing Aura shell"| EMBED["Embed the new LWC<br/>inside the Aura container"]
    Q3 -->|"Yes, existing VF page"| VF["Maintain in place —<br/>not a rewrite trigger by itself"]
    Q3 -->|No| DONE["Ship the LWC standalone"]

    style STD fill:#d9f2d9,stroke:#284,color:#000
    style APEX fill:#f9d5d3,stroke:#b23,color:#000
    style LDS fill:#d6e8f7,stroke:#246,color:#000
```

```mermaid
sequenceDiagram
    participant U as "User (browser)"
    participant C as "LWC component"
    participant LDS as "Lightning Data Service<br/>(client-side cache)"
    participant Apex as "@AuraEnabled Apex method"
    participant DB as "Database (governor-limited<br/>transaction, user mode at 67.0)"

    Note over C,LDS: Path 1 — @wire over LDS
    U->>C: page loads, recordId set
    C->>LDS: @wire(getRecord, recordId, fields)
    LDS->>LDS: check client cache first
    alt cache hit
        LDS-->>C: cached record, FLS already applied
    else cache miss
        LDS->>DB: fetch record (FLS-aware)
        DB-->>LDS: record data
        LDS-->>C: record data, cached for next consumer
    end

    Note over C,DB: Path 2 — imperative Apex call
    U->>C: user triggers an action
    C->>Apex: getTopContacts(accountId)
    Apex->>DB: SOQL WITH USER_MODE, counts against<br/>100 sync queries this transaction
    alt within limits, user has access
        DB-->>Apex: rows the running user can see
        Apex-->>C: List of Contacts
    else limit exceeded or FLS denies
        DB-->>Apex: LimitException or fewer/no rows
        Apex-->>C: exception the component must catch
    end
```

```mermaid
classDiagram
    class LWCBundle {
        +recordViewer.js : LightningElement subclass
        +recordViewer.html : template
        +recordViewer.js-meta.xml : apiVersion, isExposed
    }
    class LightningElement {
        <<framework base class>>
        +connectedCallback()
        +renderedCallback()
        +disconnectedCallback()
    }
    class ApexController {
        <<with sharing>>
        +getTopContacts(accountId) List~Contact~
    }
    class LightningDataService {
        <<platform data layer>>
        +getRecord(recordId, fields)
        +client cache, FLS-aware
    }
    class AuraComponent {
        <<legacy, maintained, no EOL>>
        +can contain an LWC child
    }
    class VisualforcePage {
        <<legacy, maintained, no EOL>>
        +HTTPS enforced as of Summer 26
    }

    LWCBundle --|> LightningElement : extends
    LWCBundle --> LightningDataService : "@wire, no Apex needed"
    LWCBundle --> ApexController : "imperative @AuraEnabled call"
    AuraComponent --> LWCBundle : "can host as child"
    VisualforcePage ..> LWCBundle : "no containment, separate surface"
```

---

## The workflow (copy this)

**1. Decide the surface before you decide the framework.** Ask whether Lightning App Builder, a standard list view, or Dynamic Forms already covers the requirement. Only proceed to a custom component if the answer is genuinely no.

**2. Scaffold the bundle with the current API version.** Create the four-file structure and set `<apiVersion>67.0</apiVersion>` (or whatever the org's current release version is) in `.js-meta.xml` deliberately — don't inherit a stale default from a copy-pasted template.

**3. Reach for `@wire` over Lightning Data Service first.** If the component's job is reading or writing fields on a known record, try the LDS wire adapters (`getRecord`, `updateRecord`, `getFieldValue` from `lightning/uiRecordApi`, or the related object-info adapters) before writing any Apex. You get caching and FLS enforcement for free.

**4. Only write `@AuraEnabled` Apex when LDS genuinely can't express the requirement.** Cross-object logic, aggregation, callouts, anything transactional — that's the signal to drop to Apex. Mark the method `with sharing` explicitly (don't rely on the 67.0 default silently doing the right thing — say it), and use `WITH USER_MODE` explicitly in SOQL rather than assuming.

**5. Design the method call against rung 5's budget, not just correctness.** Before writing the Apex, sketch what else fires in the same transaction — triggers, Flows, other wired components on the same page — and make sure your method's queries and DML fit inside the shared allowance.

**6. Wire up parent-child composition with props down, events up.** Pass data into children through `@api` properties; have children report back through `dispatchEvent(new CustomEvent(...))`, never by mutating something the parent handed them.

**7. Test the imperative path's failure modes deliberately.** Run the component as a user with restricted FLS or object access and confirm the `try/catch` around the Apex call actually surfaces something usable, rather than a raw stack trace, when the platform denies or strips a result.

**8. If the component needs to touch an existing Aura app or Visualforce page, don't plan a rewrite.** Embed the LWC as a child inside the Aura container, or leave the Visualforce page as its own surface and link between them. Neither older wing needs to be torn down for the new one to exist.

---

## Produce the artifact

The artifact for this lesson is the two-file, two-path component sketched above — build it in a real bundle and see both round trips happen:

**`accountSummary.js-meta.xml`**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>67.0</apiVersion>
    <isExposed>true</isExposed>
    <targets>
        <target>lightning__RecordPage</target>
    </targets>
</LightningComponentBundle>
```

**`accountSummary.js`**
```js
import { LightningElement, api, wire } from 'lwc';
import { getRecord, getFieldValue } from 'lightning/uiRecordApi';
import NAME_FIELD from '@salesforce/schema/Account.Name';
import getTopContacts from '@salesforce/apex/AccountController.getTopContacts';

export default class AccountSummary extends LightningElement {
    @api recordId;

    // Path 1: LDS wire adapter — no Apex, cached, FLS enforced automatically.
    @wire(getRecord, { recordId: '$recordId', fields: [NAME_FIELD] })
    account;

    get accountName() {
        return this.account?.data ? getFieldValue(this.account.data, NAME_FIELD) : '';
    }

    // Path 2: imperative Apex — real logic, subject to governor limits and user mode.
    contacts;
    contactsError;

    async connectedCallback() {
        try {
            this.contacts = await getTopContacts({ accountId: this.recordId });
        } catch (error) {
            // This is the failure mode LDS hides from you — surface it deliberately.
            this.contactsError = error?.body?.message ?? 'Unable to load contacts.';
        }
    }
}
```

**`AccountController.cls`**
```java
public with sharing class AccountController {
    @AuraEnabled(cacheable=true)
    public static List<Contact> getTopContacts(Id accountId) {
        return [
            SELECT Id, Name
            FROM Contact
            WHERE AccountId = :accountId
            WITH USER_MODE
            LIMIT 5
        ];
    }
}
```

Deploy both, drop the component on a record page in Lightning App Builder, and confirm two things by inspecting the browser network tab: the LDS-backed `accountName` resolves without a visible Apex request at all (or serves from cache if another wired component on the page already fetched it), while the `getTopContacts` call is a distinct request whose failure path you can trigger by testing as a user without read access to Contact.

---

## Pitfalls

### 1. Assuming Aura or Visualforce is going away and planning a rewrite around that assumption

**Mistake:** Scoping a project as "migrate the legacy Aura app to LWC before it's deprecated."

**Problem:** No end-of-life has been announced for either Aura or Visualforce. Summer '26 actively added HTTPS enforcement to Visualforce — that's maintenance investment, not sunset signaling. A rewrite scoped around an imaginary deadline burns budget on urgency that doesn't exist and usually crowds out work that actually matters.

**Fix:** Treat both as legacy you interoperate with. Migrate opportunistically when you're already touching that surface for a real reason, not on a manufactured timeline.

---

### 2. Reaching for imperative Apex before checking whether LDS can do the job

**Mistake:** Writing an `@AuraEnabled` method to fetch a single record's fields when `@wire(getRecord, ...)` would have done it.

**Problem:** You've traded caching, automatic FLS enforcement, and less code for a hand-rolled round trip that now has to handle its own errors, its own permission checks, and its own governor-limit accounting — for something LDS already solved.

**Fix:** Default to LDS wire adapters for straightforward record work. Drop to Apex only when the requirement is genuinely beyond what LDS expresses — cross-object logic, aggregation, callouts.

---

### 3. Building a custom component before checking what Dynamic Forms or App Builder already does

**Mistake:** Writing a component to conditionally show or hide fields based on record type, when Dynamic Forms' visibility rules already do exactly that declaratively.

**Problem:** Custom code an admin can't touch, that needs deployment to change, replacing a configuration surface that was built for precisely this.

**Fix:** Before scoping a component, spend ten minutes in Lightning App Builder checking what standard components and Dynamic Forms field visibility can already express.

---

### 4. Leaving `.js-meta.xml` at a stale API version and wondering why new syntax doesn't work

**Mistake:** Copy-pasting a bundle template from an older component and never updating `<apiVersion>`.

**Problem:** The bundle silently doesn't get the current release's features — new component capabilities, new base component behaviors — because it's still declaring an older version. This mirrors the version-pinning behavior from rung 1 exactly, and it's just as easy to miss.

**Fix:** Set the API version deliberately when scaffolding a new bundle, and treat it as a value worth checking, not a template artifact to ignore.

---

### 5. Using a `data:` URI for generated or embedded image content

**Mistake:** Building a base64 data URI (`data:image/png;base64,...`) to preview a generated thumbnail or embed a small image inline, the way you might on a plain web page.

**Problem:** Lightning Web Security blocks the `data:` URI scheme. The image silently fails to render, or the browser reports a security policy violation, and it's not obvious from the component code alone why.

**Fix:** Build a `Blob` and use `blob:` object URLs instead.

---

### 6. Not catching the imperative Apex call's failure path

**Mistake:**
```js
async connectedCallback() {
    this.contacts = await getTopContacts({ accountId: this.recordId });
}
```

**Problem:** No `try/catch`. If the Apex method throws — a governor limit exceeded, a `WITH USER_MODE` query returning fewer rows than expected because of FLS, a null `accountId` — the promise rejection is unhandled and the component shows nothing useful, or throws an unhandled rejection into the console that the user never sees explained.

**Fix:** Wrap the call, extract `error.body.message` (the shape Apex exceptions surface as when re-thrown to the client), and give the component a way to display it — this is the cost of the imperative path, and it's yours to pay because LDS was hiding an equivalent cost from you on the other path.

---

### 7. Forgetting that `with sharing` on the controller doesn't stand alone — it's rung 7's whole model

**Mistake:** Assuming that marking the Apex controller `with sharing` is the complete security story for the component.

**Problem:** `with sharing` controls record-level access via sharing rules. It says nothing about field-level security on its own — that's why the query also needs `WITH USER_MODE` (or equivalent explicit enforcement) rather than relying on an implicit default. Skipping the explicit FLS enforcement means a user without access to a field can still have that field's value returned by a query that only checked record sharing.

**Fix:** Be explicit about both layers in every `@AuraEnabled` method: `with sharing` (or a deliberate `without sharing` with a documented reason) on the class, and `WITH USER_MODE` on the query, rather than trusting whichever default the compiled API version happens to apply.

---

## Terms used

**LWC bundle**
The folder-based unit of a Lightning Web Component: the `.js` class, `.html` template, and `.js-meta.xml` configuration file together, named after the folder.

**`.js-meta.xml`**
The bundle's configuration file — declares `apiVersion`, exposure (`isExposed`), and which page types the component can target. Not executable code.

**`@track`**
Decorator marking a property whose internal mutations (not just reassignment) should trigger a re-render.

**`@api`**
Decorator marking a property or method as part of the component's public contract — settable from outside by a parent or a page.

**`@wire`**
Decorator that connects a property or function to a data source (an LDS adapter or an `@AuraEnabled` Apex method) and re-invokes automatically when its reactive (`$`-prefixed) parameters change.

**Reactive parameter**
A `@wire` parameter prefixed with `$`, telling the framework to re-fire the wire whenever the referenced property changes, rather than treating it as a one-time static value.

**Lifecycle hooks**
The predictable sequence of methods (`constructor`, `connectedCallback`, `renderedCallback`, `disconnectedCallback`) a component passes through as it enters and leaves the DOM.

**Custom event / `dispatchEvent`**
The mechanism a child component uses to communicate upward to its parent, carrying a payload in `event.detail`. Complements the downward `@api` prop flow — props down, events up.

**Lightning Data Service (LDS)**
The platform's client-side record data layer. Provides shared caching across components on a page and automatic field-level security enforcement, reachable through `@wire` adapters like `getRecord`, with no Apex required.

**`@AuraEnabled`**
Annotation exposing an Apex method to Lightning components (both Aura and LWC), called either imperatively (`await someMethod(...)`) or via `@wire`.

**`cacheable=true`**
An `@AuraEnabled` modifier that makes a method wireable and cacheable client-side like an LDS call — restricted to read-only work, since writes can't safely be cached.

**`WITH USER_MODE`**
The API 67.0+ SOQL clause that explicitly enforces the running user's object, field, and sharing access on a query — the replacement for the retired `WITH SECURITY_ENFORCED`. Covered in depth in rung 7.

**Aura**
Salesforce's first component framework — still maintained, no announced end-of-life, capable of hosting LWCs as children.

**Visualforce**
Salesforce's original server-rendered page framework — still maintained, no announced end-of-life; Summer '26 added mandatory HTTPS enforcement for custom domains and Visualforce pages as active hardening, not a sunset signal.

**Dynamic Forms**
Declarative field placement and visibility control on record pages, configured through Lightning App Builder without a page layout or custom component — one of the standard capabilities worth checking before building an LWC.

**Lightning Web Security (LWS)**
The security architecture governing what LWC code can do in the browser — including blocking the `data:` URI scheme, which is why generated or embedded image content should use `blob:` URLs instead.

**`blob:` URL**
A browser-generated object URL pointing at an in-memory `Blob`, the LWS-compliant replacement for `data:` URIs when displaying generated or dynamic binary content.

---

## Going deeper

**What to study next**

- **Lightning Message Service (LMS)** — a publish-subscribe channel for communication between components that aren't in a direct parent-child relationship, including across Aura and LWC and even Visualforce boundaries. The tool for when "props down, events up" doesn't fit because the components aren't related in the DOM tree.
- **`lightning/uiRecordApi` and `lightning/uiObjectInfoApi`** — the fuller LDS surface beyond `getRecord`: `updateRecord`, `deleteRecord`, `createRecord`, and object/picklist metadata adapters that let you build forms without ever writing Apex.
- **Base Lightning components (`lightning-*`)** — the standard component library (`lightning-input`, `lightning-datatable`, `lightning-record-edit-form`, and dozens more) that often replaces a custom component outright, the same way Dynamic Forms replaces custom field-visibility logic.
- **Jest testing for LWC** — `@lwc/jest`-based unit testing for component logic, separate from Apex test coverage, letting you verify wiring, event dispatch, and rendering logic without a live org.
- **Experience Cloud (community) targeting** — LWCs and Aura components can also target public- or partner-facing sites, which introduces a different, wider security surface than an internal record page and is worth studying before building anything customer-facing.

**Bridge to rung 9 — Release Engineering, Packaging, and Data Migration**

You can now build the UI layer and choose correctly between LDS and Apex. But a bundle, a controller class, and a `.js-meta.xml` file are all just metadata sitting in your sandbox until something moves them into production reliably and repeatably. Rung 9 covers how that metadata actually travels — source-tracked development with the `sf` CLI, unlocked packages versus change sets, and the data migration discipline that makes a load re-runnable instead of a one-time hope.
