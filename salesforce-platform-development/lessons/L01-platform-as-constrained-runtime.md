# L01 — The Platform as a Constrained Multi-Tenant Runtime

> **Salesforce is not a server you rent, it is an apartment you're assigned a unit in**: thousands of other tenants share the same building, the same plumbing, the same electrical panel, and the landlord enforces hard rules on every unit so that nobody's renovation can take down the building.

**Tier:** Beginner  ·  **Lesson handle:** A one-paragraph explanation, in your own words, of why "deploying to Salesforce" means moving metadata rather than shipping a binary, plus a worked example of one Apex class or LWC component whose `.cls-meta.xml` or `.js-meta.xml` API version you deliberately choose and justify.

---

## Intuition

Picture two very different buildings.

The first is a house you own outright. You bought the land, you poured the foundation, you wired the electrical panel yourself. If you want a room that draws twice the normal amperage, you upgrade your own breaker box. If your neighbor's toaster catches fire, it does not touch your circuits. There is no landlord to ask permission from, and no shared meter that caps how much power your whole street can draw at once. This is what it feels like to run your own application server: you provision the CPU, you own the process, and if you want more headroom you buy more hardware.

The second is a high-rise apartment building with four thousand units. You don't own the electrical panel — the building owns one shared panel, and every unit's wiring taps into it. You didn't pour the foundation. You can renovate the inside of your unit extensively — new paint, new fixtures, knock out a non-load-bearing wall — but you cannot touch the building's structural beams, its shared water main, or its central electrical capacity. And critically: the building enforces a hard rule that no single unit may draw more than a fixed amount of current at once, no matter how badly you want to run four space heaters simultaneously. That rule isn't there to annoy you. It's there because if your unit could draw unlimited current, the whole building's electrical system could brown out, and everyone else's lights would flicker along with yours.

Salesforce is the high-rise. When you write Apex code or build a Lightning web component, you are renovating your unit inside a building where thousands of other organizations ("orgs") — completely different companies, completely different data, completely unaware of each other — are running their own customizations on the same shared physical infrastructure at the same time. The platform is **multi-tenant**: one running system, one shared pool of compute and memory, serving many separate customers who never see or touch each other's data, but who share the underlying capacity.

This single fact — that you are one tenant among many on shared infrastructure — is the reason nearly everything else about developing on Salesforce looks the way it does. It's why there are hard ceilings on how many database queries your code can run in one transaction (Lesson 5). It's why you cannot open a raw socket, spin up a background daemon, or write to a local filesystem — there is no "local" to write to; you don't have a machine, you have a unit in a shared building. It's why your code doesn't get compiled into a binary and copied onto a server the way a Node.js app or a Rails app does — instead, what you write gets stored as **metadata**, a description of behavior that the platform's shared runtime interprets on the fly, for every tenant, using the same running system.

Once you internalize "I am a tenant in a shared building, not an owner of a private house," a huge number of Salesforce's rules stop looking arbitrary and start looking like the obvious consequence of the multi-tenant design. That reframe is the entire point of this lesson.

---

## What's actually happening

### No shell, no filesystem, no long-running process — and why

If you've written backend code before, you're used to having a machine underneath you: a filesystem you can write temp files to, a process that keeps running between requests, maybe a background worker you can leave chugging away for hours, a shell you could theoretically `ssh` into if you had access. None of that exists for you as a Salesforce developer, and it's not a missing feature — it's structurally impossible in a shared-tenant system.

If your code could spin up a long-running background process, that process would compete for shared CPU with every other tenant's code, indefinitely, with no natural end. If your code could write arbitrary files to a shared filesystem, one tenant's runaway write could fill disk for everyone. If you could `ssh` into "your" server, there would need to be a server that's yours alone, which defeats the entire economic and operational model of multi-tenancy — one shared system serving many customers cheaply because the infrastructure itself is not duplicated per customer.

So instead, your code runs in short, bounded **transactions** — a request comes in, your Apex executes, it does its work within a tight resource budget, and it finishes. There is no process that outlives the transaction. There is no local disk. Anything you need to persist goes into the Salesforce database, not a file. Anything long-running gets chopped into asynchronous chunks (queued jobs, batch jobs, scheduled jobs) that each still individually obey the same bounded-transaction rules — they just get to run more of those bounded transactions, one after another, rather than running forever in one continuous process. You'll meet those bounded, non-negotiable resource ceilings by their proper name — **governor limits** — in Lesson 5. For now, just absorb the shape of the constraint: nothing runs forever, nothing writes to a private disk, and every unit of work has to fit inside a budget that the building sets, not you.

### Your application is metadata, not a deployed binary

Here is the idea that reframes everything else in this guide, so it's worth sitting with.

In a normal application stack, you write source code, a compiler or bundler turns it into an artifact — a binary, a JAR, a bundle of JavaScript and static assets — and you deploy that artifact onto a server you control. The server just runs what you gave it. The server doesn't know or care what "shape" your application has; it just executes the binary.

On Salesforce, there is no server you control to deploy a binary onto. Instead, there is one shared runtime, operated by Salesforce, and your entire application — your custom objects, your fields, your page layouts, your Apex classes, your Lightning components, your validation rules, your automation — is stored as **metadata**: structured descriptions of what your org should do, sitting alongside every other tenant's metadata in the same underlying system. When a user in your org clicks a button, the shared runtime reads your org's metadata, figures out what behavior you've defined, and interprets it on the fly. Apex classes do get compiled (into an intermediate form the runtime executes), but the crucial point is that they're compiled and interpreted *within* the shared runtime, not shipped as a standalone artifact you deploy onto infrastructure you own.

This is why, later in this guide (Lesson 9), "deploying" on Salesforce means something conceptually different than it does elsewhere. You're not copying a binary onto a server. You're moving a set of metadata definitions — this object, that field, this Apex class, that Lightning component bundle — from one org (say, a sandbox where you built and tested it) into another org (say, production), where the shared runtime will start interpreting your metadata as part of that org's configuration. The mental model to hold onto: **deployment is metadata movement between orgs, not binary distribution to a server.**

```mermaid
flowchart LR
    subgraph normal["Normal app stack"]
        direction TB
        A1["Source code"] --> A2["Compile / bundle"]
        A2 --> A3["Binary / bundle artifact"]
        A3 --> A4["Deploy to YOUR server"]
        A4 --> A5["Server just executes it"]
    end

    subgraph sf["Salesforce"]
        direction TB
        B1["Source (Apex, LWC, config)"] --> B2["Stored as metadata"]
        B2 --> B3["Move metadata between orgs<br/>(sandbox to production)"]
        B3 --> B4["Shared runtime interprets it<br/>alongside every other tenant"]
    end
```

Everything you build — every object, field, Apex class, trigger, flow, and Lightning component — is a metadata definition sitting in this shared, interpreted system. That's not a limitation bolted on top of "real" development. It *is* the platform.

### Governor limits are the building's electrical panel

Because you and thousands of other tenants share one running system, the platform cannot let any single tenant's code run unboundedly — one runaway loop in one org's Apex trigger could otherwise degrade performance for every other org sharing that infrastructure. So the platform enforces hard, non-negotiable ceilings on what any single unit of work (a transaction) can do: how many database queries it can issue, how many rows it can touch, how much CPU time it can consume, how much memory it can allocate.

You will learn the actual numbers in Lesson 5 — this lesson isn't the place for them. What matters right now is the *shape* of the idea: these ceilings exist because the runtime is shared, they apply per-transaction, and they are the same conceptual mechanism as the building's electrical panel capping how much current your unit can draw. It's not personal, and it's not adjustable by asking nicely — it's the physics of a shared building.

```mermaid
flowchart TD
    subgraph orgs["Many tenant orgs, each with their own metadata"]
        O1["Org A metadata<br/>(objects, Apex, LWC)"]
        O2["Org B metadata"]
        O3["Org C metadata"]
        O4["... thousands more"]
    end

    O1 --> RT["Shared multi-tenant runtime"]
    O2 --> RT
    O3 --> RT
    O4 --> RT

    RT --> GATE{"Governor limits<br/>(per-transaction ceilings:<br/>queries, rows, CPU, memory)"}
    GATE -->|"within budget"| OK["Transaction completes"]
    GATE -->|"budget exceeded"| FAIL["Transaction throws<br/>a limit exception"]

    RT -. "each component also carries its own<br/>API version, independent of the others" .-> VER["Per-component API version<br/>(pins behavior to a release)"]
```

### Per-component API version pinning — a gift and a trap

Here is a detail that surprises people coming from other stacks, where the whole application usually moves to a new runtime version all at once. On Salesforce, that is not how upgrades work.

Every Apex class, every Lightning web component bundle, and most other metadata types individually declare which **API version** they were written against — a number, tied to a specific seasonal release, embedded in that component's own metadata (for Apex, in the class's associated metadata; for an LWC bundle, in its `.js-meta.xml` configuration file). This means the platform can roll out new releases three times a year without silently changing the behavior of every class and component you've already written. A class you wrote two years ago, pinned to an old API version, keeps behaving exactly the way it did two years ago — even while the platform underneath it has moved through several newer releases — until *you* deliberately edit that class's version number upward.

This is genuinely a gift: it means you are never forced to deal with a flag-day where every component in your org changes behavior simultaneously on a release weekend. You can upgrade one class at a time, test it, and move on to the next, at your own pace.

But it is also a trap for the careless. Bumping a component's API version is not a cosmetic metadata edit — it can change real runtime behavior, because a version bump is how you *opt into* whatever behavior changes shipped in that release. A concrete instance of this you'll study closely in Lesson 7: bumping an existing Apex class from an older API version up to a version at or above 67.0 can change how that class enforces the running user's object and field-level permissions on the same queries it has always run, purely because of the version number in its metadata — no other line of code needs to change. So "just bump the version, it's a small number" is a habit worth breaking early. Every version bump is a question — "what changed in the releases between where this component was and where I'm moving it to?" — not a reflex.

```mermaid
stateDiagram-v2
    [*] --> WrittenAtV65: Component authored,<br/>pinned to API 65.0

    WrittenAtV65 --> WrittenAtV65_Spring: Spring '26 ships<br/>(component behavior FROZEN,<br/>still reads as v65.0)
    WrittenAtV65_Spring --> WrittenAtV65_Summer: Summer '26 ships,<br/>API 67.0 becomes current<br/>(component STILL frozen at v65.0)
    WrittenAtV65_Summer --> WrittenAtV65_Winter: Winter '27 preview begins<br/>(component STILL frozen at v65.0)

    WrittenAtV65_Winter --> DeveloperBumpsVersion: Developer deliberately<br/>edits metadata to API 67.0+
    DeveloperBumpsVersion --> NewBehavior: Component now opts into<br/>every behavior change through 67.0<br/>(e.g. stricter permission enforcement)

    NewBehavior --> [*]
```

The core discipline this teaches: a seasonal release shipping does not, by itself, change what any of your existing code does. Behavior only changes for a given component when a human deliberately edits that component's declared API version. Three releases a year happen to the platform; behavior changes happen to your code only when you ask for them.

### The release cadence, precisely

Salesforce ships three seasonal releases per year — conventionally Spring, Summer, and Winter — each identified by both a season/year name and a numeric API version.

As of this writing, **Summer '26 is the current production release, at API version 67.0.** Its production release weekends landed May 9, June 5, and June 12, 2026 (Salesforce rolls a release out to different groups of orgs across a few weekends rather than flipping every org on the same day). The next release, **Winter '27, begins its sandbox preview phase on August 28, 2026** — meaning orgs that want early access to test against Winter '27 functionality need to be on a preview-enabled sandbox instance by August 27, 2026. Do not treat Winter '27's eventual API version number or its production release dates as known yet; they are not confirmed here, and you should look them up fresh when you need them rather than assuming a pattern.

This cadence matters practically in two ways. First, it means "what version is the platform on" is a moving target you should expect to re-check periodically, not a fact to memorize once. Second, combined with per-component version pinning, it means your org can simultaneously contain components written against several different past API versions, all coexisting, all behaving exactly as they did when they were last touched — while new components you write today default to whatever the current version is. That coexistence is normal and by design, not a sign that your org's metadata is "out of date."

### Setup orientation: telling the three kinds of metadata apart

The last piece of grounding for this lesson is learning to look at Setup — Salesforce's central administration screen — and correctly categorize what you're looking at, because the three broad categories of metadata behave differently and are owned by different parties.

**Standard metadata** ships with the platform itself. Standard objects like Account, Contact, Opportunity, and their standard fields exist in every org by default, defined by Salesforce, not by you. You can extend them (add custom fields, add automation), but you did not create them and you cannot delete the object itself.

**Custom metadata** is what you, or an admin/developer at your organization, built inside your specific org: custom objects, custom fields, Apex classes, Lightning components, custom automation. This is "your" application, in the sense that it's the metadata your team authored to model your business — but remember, it's still interpreted by the same shared runtime as everyone else's custom metadata, and it's still subject to the same governor limits.

**Managed package metadata** comes from a third party — often an AppExchange vendor — and is installed into your org as a packaged, versioned unit. The defining trait of managed package metadata is that you generally cannot directly edit its internals the way you can your own custom metadata; the package vendor controls upgrades to it, and it's designed to be extended (through documented extension points) rather than modified in place. When you're reading through Setup and you see components with an unfamiliar prefix before their name (a namespace, assigned to that package), that's your signal you're looking at managed package metadata, not something your own team built.

Learning to tell these three apart on sight — standard object versus custom object versus something a namespace prefix tells you came from a package — is a basic orientation skill you'll use constantly for the rest of this guide, especially once you get to Lesson 2's discussion of schema and Lesson 10's discussion of when to extend existing metadata versus building something new.

---

## The workflow (copy this)

A repeatable way to orient yourself whenever you open an unfamiliar Salesforce org or pick up an unfamiliar component for the first time:

**Step 1: Identify what kind of metadata you're looking at.**
Standard, custom, or managed package? Check for a namespace prefix (packaged), check whether it's one of the well-known standard objects, or otherwise assume custom. This single question changes what you're allowed to do to it.

**Step 2: Check its declared API version.**
For an Apex class, find the version it was saved against. For a Lightning web component bundle, open its `.js-meta.xml` and read the `<apiVersion>` value. Do not assume it matches the org's current release — assume it doesn't, until you've checked.

**Step 3: Ask what changed between that version and the current one.**
If you are about to edit this component, and especially if you're about to bump its version, look up what behavior changes shipped between its current pinned version and the version you're moving it to. Treat this as mandatory research, not an afterthought.

**Step 4: Remember there is no server underneath you.**
If you find yourself reaching for "write to a temp file," "spin up a background worker," or "just SSH in and check," stop — that instinct is importing assumptions from a different kind of stack. Reframe the problem in terms of bounded transactions and the shared database.

**Step 5: Assume your transaction has a budget, even before you know the numbers.**
You'll learn the specific governor limit numbers in Lesson 5. Until then, write code as though every loop, every query, and every DML statement is metered — because it is.

---

## Produce the artifact

The handle for this lesson is a short written explanation plus one small, real decision. Do both.

**Part 1 — the explanation.** In your own words, one paragraph, answer: why does "deploying" on Salesforce mean moving metadata between orgs rather than shipping a compiled binary to a server? Your answer should reference the shared multi-tenant runtime, not just repeat the definition of the word "metadata."

**Part 2 — the version decision.** Pick one small unit of work you could plausibly build: either a trivial Apex class (even a one-method utility class) or a trivial Lightning web component. Write down:

```
COMPONENT: [name / one-line purpose]
TYPE: [Apex class | LWC bundle]
API VERSION I'm pinning it to: [number]
WHY this version and not an older or newer one:
  [your reasoning — e.g. "pinning to the current release because this is
  new code with no legacy behavior to preserve, so there's no reason to
  pin older" or "pinning to an older version deliberately because I want
  to test how a specific pre-67.0 default behaves before I opt into the
  newer default"]
WHAT I would need to re-check before ever bumping this version later:
  [name the category of behavior change you'd need to research —
  you don't need the specifics yet, just the discipline of naming
  the question]
```

This exercise is small on purpose. The goal isn't the artifact itself — it's building the reflex of treating "what API version is this pinned to, and why" as a question you ask about every component, every time, rather than a detail you only notice when something breaks.

---

## Pitfalls

**Pitfall 1: Treating Salesforce like "just another cloud host."**
The tell: reaching for patterns from a normal server stack — background daemons, local file writes, unbounded loops — without stopping to ask whether they're even possible here.
Fix: Before writing code that assumes a long-running process or local disk, ask explicitly: "is there a server under me here, or am I a tenant in a shared runtime?" On Salesforce, the answer is always the latter, and that answer should change your design before you've written a line.

**Pitfall 2: Assuming a new release changes your existing code's behavior automatically.**
The tell: worrying that a seasonal release "might break" a class you wrote months ago, without checking that class's pinned API version first.
Fix: Remember that behavior is frozen per-component until someone deliberately bumps that component's version. A release shipping is not, by itself, an event that changes what your code does.

**Pitfall 3: Bumping an API version as a reflex, without researching what changed.**
The tell: editing a component's version number up "to stay current" as routine maintenance, with no investigation of what behavior differences exist between the old and new version.
Fix: Treat every version bump as opting into a set of behavior changes you are responsible for understanding first. Lesson 7 gives you a concrete, high-stakes example of why this matters.

**Pitfall 4: Confusing "custom" with "yours to freely modify."**
The tell: assuming that because a component doesn't have an obvious namespace prefix, it's safe to edit however you like.
Fix: Custom metadata built by your own team is indeed yours to change — but double-check for a namespace prefix before assuming that. Managed package metadata can sometimes look unprefixed in certain views depending on how it's surfaced; when in doubt, check the component's source/package origin before editing.

**Pitfall 5: Memorizing today's release name and version as if it were permanent.**
The tell: hardcoding "Summer '26 / API 67.0" into your mental model as *the* current state of the platform, indefinitely.
Fix: The cadence is three releases a year, on a predictable rhythm — but the specific season and version you should treat as current is whatever is actually current when you're doing the work, not what a lesson written on a particular date told you. Re-check it.

---

## Terms used

- **Multi-tenant runtime:** A single running system that serves many separate customer organizations ("tenants") simultaneously, sharing the same underlying infrastructure while keeping each tenant's data and configuration isolated from the others.

- **Org (organization):** One tenant's complete Salesforce environment — its data, its metadata, its users, its configuration — isolated from every other org even though all orgs run on the same shared platform.

- **Metadata:** Structured descriptions of behavior and configuration (objects, fields, Apex classes, Lightning components, automation, and more) that the platform's shared runtime interprets at execution time, rather than a compiled artifact you deploy onto infrastructure you control.

- **Transaction:** A bounded unit of work executed by the platform's runtime — for example, everything that happens in response to a single request. Governor limits apply per transaction.

- **Governor limit:** A hard, non-adjustable per-transaction ceiling the platform enforces (on things like database queries, rows retrieved, CPU time, and memory) so that no single tenant's code can degrade the shared runtime for other tenants. Covered in depth in Lesson 5.

- **API version:** A number, declared individually by each metadata component (an Apex class, an LWC bundle, and most other metadata types), that pins that component's behavior to a specific seasonal release. A component keeps behaving as it did at its pinned version until that version number is deliberately changed.

- **Seasonal release:** One of the three yearly platform-wide upgrades to Salesforce (conventionally named Spring, Summer, and Winter), each carrying a new API version and a set of new or changed platform behaviors. Releases roll out across multiple release weekends rather than to every org at once.

- **Sandbox preview:** A period before a seasonal release reaches production during which orgs can opt certain sandbox instances into the upcoming release early, to test against it before it goes live broadly.

- **Standard metadata:** Metadata that ships with the platform itself (standard objects like Account and Opportunity, and their standard fields), defined by Salesforce rather than by any individual tenant.

- **Custom metadata:** Metadata authored by a tenant's own team — custom objects, fields, Apex classes, Lightning components, and automation built to model that organization's specific business.

- **Managed package metadata:** Metadata installed from a third-party package (commonly from the AppExchange), generally not directly editable by the installing org, versioned and upgraded by the package vendor, and identifiable by a namespace prefix on its component names.

- **Namespace prefix:** A short identifier prepended to the names of components belonging to a managed package, used to distinguish packaged metadata from the installing org's own custom metadata and to avoid naming collisions between packages.

---

## Going deeper

**Read:**
- Before your next lesson, skim whatever official release notes exist for the current seasonal release (search for the release name plus "release notes" on Salesforce's developer site). You don't need to read them cover to cover — just get a feel for how release notes are organized and what kinds of changes they typically announce.
- Look up how to find a component's declared API version directly in your own org's Setup, for both an Apex class and a Lightning web component bundle. Confirming you can find this yourself, rather than taking it on faith, will pay off constantly through the rest of this guide.

**Practice:**
- Open Setup in any org you have access to (a free developer-signup org is fine if you don't have one). Find one standard object, one custom object, and — if any packages are installed — one piece of managed package metadata. Write down how you told each one apart.
- Pick any existing Apex class or LWC bundle you can find (in a sample repo, a trailhead exercise, or your own org) and identify its pinned API version without being told what it is.

**Bridge to Lesson 2 — Objects, Fields, and Relationships:**
This lesson established the *runtime* you're building inside: shared, bounded, metadata-driven, versioned per component. Lesson 2 turns to the *shape* of what you build inside that runtime — objects and fields, which together form your org's schema. On most platforms, "the schema" is a supporting detail behind the application. On Salesforce, because so much of the platform's behavior (page layouts, automation, permissions, reporting) is generated directly from the schema rather than hand-coded on top of it, the schema effectively *is* the application to a degree that's worth taking seriously from the very next lesson onward.
