# Architect Judgment — Extend, Integrate, or Build Outside

> **The platform is a powerful tenant of a building you don't own**: the architect's job is deciding what lives inside that building, what lives next door, and how the two talk to each other without hitting a wall that was scheduled for demolition years in advance.

**Tier:** Master  ·  **Lesson handle:** Write a one-page placement memo for a real or plausible feature that states where it lives (on-platform, off-platform, or split), names the axes that decided it, and specifies the integration surface with its retirement-aware version floor.

---

## Intuition

Imagine you've been handed the keys to a large, well-run apartment building. The building has excellent shared infrastructure — a lobby staff who greet every visitor consistently (the security model), a maintenance crew that keeps the pipes and wiring to code (governor limits and platform upgrades), and a strict lease that says the building's owner runs three renovation cycles a year whether you're ready or not (the release cadence). You don't own the building. You rent a very capable unit inside it, and in exchange for the convenience of never having to fix a boiler yourself, you agree to live within the building's rules.

Now someone asks you to open a small manufacturing shop. Do you put the lathes and the compressor and the industrial ventilation inside your apartment? You could try. But the building wasn't built for that load, the lease doesn't allow it, and the maintenance crew will shut you down the first time you trip a breaker for the whole floor. The sane answer is: rent a warehouse down the street, run a dedicated line between the two buildings, and use the apartment for what apartments are good at — people, paperwork, and the front desk.

This is the whole of platform architecture judgment. Salesforce is an extraordinarily good building for record-centric business processes with human approvers, admin-tunable configuration, and predictable transaction volumes. It is a bad building for a video transcoding pipeline, a public API that needs to answer in ten milliseconds at ten thousand requests a second, or a system that ingests a firehose of IoT telemetry. The question every senior engineer eventually has to answer, in front of a room that includes admins, other developers, and someone holding the budget, is: does this feature belong inside the building, next door, or split across both — and if it's split, what's the wire between them, and will that wire still be plugged in two release cycles from now?

This lesson is not about how to write a trigger or a Flow. It's about the judgment call that happens before any of that — the one that determines whether everything you build in L01 through L09 was even the right thing to build here.

---

## What's actually happening

### The three axes that actually decide the question

Every "should this live on Salesforce" conversation collapses into noise unless you pin it to concrete axes. There are three that matter, and none of them are about developer preference or which language the team likes.

**Axis 1 — Grain: what shape is the work?**

Salesforce is built around records, relationships, and human-paced workflow. A record-centric process — an opportunity moving through stages, a case being triaged and escalated, an approval chain that needs a manager to click a button — fits the grain of the platform extremely well. The data model *is* the application (L02); the automation tools *are* built to sit on top of records with human approvers in the loop (L03, L04).

Work that does not fit that grain:
- **Heavy compute.** Video encoding, large-scale numerical simulation, machine learning training — anything where the bottleneck is CPU-bound work measured in minutes, not milliseconds. Apex's CPU time limit exists precisely because the platform was never built to be a compute farm (L05).
- **High-throughput streaming.** A firehose of sensor data arriving at thousands of events per second has no comfortable home in a system whose async job counts and per-transaction row limits are tuned for business documents, not telemetry streams.
- **Low-latency public traffic.** A public-facing endpoint that needs sub-50ms responses under unpredictable spiky load is fighting the platform's multi-tenant governor model at every request. Salesforce was not built to be your CDN-fronted public API.
- **Large unstructured data.** Salesforce stores records and related files, but it is not a data lake. If the core asset is video, imagery, or bulk log data measured in terabytes, that asset belongs in storage built for it, with Salesforce holding metadata and pointers rather than the payload.

The test isn't "can Apex technically do this." Apex can technically do almost anything in small enough pieces. The test is whether the *shape* of the work — record-centric, human-paced, admin-configurable — matches what the platform was built to reward.

**Axis 2 — Limits and cost: what does the budget actually say?**

Two different kinds of "cost" live on this axis, and conflating them is a common mistake.

The first is the **governor limit ceiling** (L05): 100 synchronous SOQL queries, 50,000 rows retrieved, 10,000ms of CPU time per synchronous transaction, 150 DML statements, and so on. These are not soft guidelines you can request an exception to — they are architectural constraints baked into the runtime, the same way a building's electrical panel has a fixed number of breaker slots. If your design requires touching more rows, running more queries, or burning more CPU than the ceiling allows in a single transaction, no amount of clever Apex changes the ceiling. You either restructure the work into async chunks that each fit under the ceiling, or the work doesn't belong in that transaction at all.

The second is **priced cost**: storage and licenses. Every record, every file, every piece of Big Object data occupies storage that is metered and billed. Every user who touches the org needs a license, and license tiers gate which features and API call volumes are available. A design that stores millions of high-volume, low-value log rows directly as Salesforce records isn't just flirting with query selectivity problems (L06) — it's also renting warehouse space at apartment-building prices. The architectural ceiling (governor limits) tells you what's *possible* in a transaction; the pricing model tells you what's *sane* to store and who's allowed to touch it. Both belong in the same conversation, because a design that clears the governor-limit ceiling by paying for enough async jobs and enough storage can still be the wrong answer economically.

**Axis 3 — Ownership and cadence: whose building is this, and how often does it get renovated?**

This is the axis engineers underweight most, because it isn't visible in a code diff.

You are not the only tenant. Your Apex trigger runs in the same execution context as everyone else's automation on that object — a runaway transaction you wrote can starve limits shared by a completely unrelated team's process on the same object graph. Your design has to assume it is one voice in a room, not the only one.

The org is also **upgraded three times a year, on a schedule you don't control** (Spring, Summer, Winter). A class you compile at one API version keeps behaving the way it did when you compiled it — metadata is version-pinned per component — but the platform underneath it keeps moving, and eventually you or someone else bumps that version number, at which point behavior can change under you (the v67 user-mode shift in L07 is the textbook example: bumping an existing class to a new API version can silently return fewer rows or throw on fields the running user can't see). Architecture that assumes "our code never changes so it's safe" is wrong twice — once because dependencies move even when you don't touch them, and once because eventually someone will touch them.

And there's a governance dimension that's easy to miss: **putting logic in code takes it out of an admin's hands.** A Flow that a business analyst can read, adjust, and redeploy without engineering involvement is a very different kind of asset than an Apex class that requires a deployment pipeline and a developer's attention to change a single threshold value. Moving something from declarative to code is not neutral — it's a transfer of who can change the business rule tomorrow, and it should be a deliberate choice, not a side effect of "Apex felt more familiar."

### Reading the three axes together

None of these axes work alone. A record-centric approval process (good grain) that needs to process ten million records nightly (bad limits fit) might still belong on-platform if you route the heavy lifting through an async pattern designed for volume — or it might mean the volume itself signals this isn't a Salesforce-shaped problem anymore. A low-latency public API (bad grain) that only serves internal admins twice a day (loose limits, low stakes) might be tolerable to build on-platform anyway, because the cost of building and operating a second system outweighs the discomfort of a slow endpoint nobody urgent is waiting on.

The judgment call is: score the feature against grain, limits/cost, and ownership/cadence, and see where two or three axes agree. When they agree, the placement decision is easy to defend. When they disagree, you write down the disagreement and make an explicit tradeoff call — that write-up is the actual deliverable of this lesson, not a diagram.

### The integration surface, and its retirement calendar

Once you decide something lives off-platform — wholly or in part — you need a wire between the buildings. Salesforce offers several, and each has a different shape and a different set of dates you cannot ignore.

**REST and SOAP APIs.** The general-purpose way to move data in and out of Salesforce, or to call into Salesforce, or to have Salesforce call out. Both exist and both are actively used, but they are not interchangeable in how they age. Platform API versions **21.0 through 30.0 are already retired** — calls on those versions fail today, not eventually. Versions **31.0 through 40.0 are deprecated starting Summer '27 and fully retired in Summer '28** (around June 1, 2028). Any integration you build or maintain needs to be pinned to **API version 41.0 or later** to avoid inheriting a countdown you didn't choose. On the SOAP side specifically, the **`login()` call for API versions 31.0 through 64.0 retires in Summer '27** — if you have legacy SOAP integrations authenticating this way, the fix is to move to OAuth flows and External Client Apps rather than patch the old login call forward. As of API 67.0, SOAP API also accepts JWT access tokens in the `sessionId` header, which is the modern path for SOAP consumers that still need to exist.

**Platform Events and Change Data Capture (CDC).** Instead of an off-platform service polling Salesforce or making a callout on every single record change, these give you an event stream: Salesforce publishes an event when something happens (a custom business event you define, or in CDC's case, automatic change notifications on standard and custom objects), and subscribers outside the platform listen for it. This inverts the integration direction from "off-platform system reaches in and asks" to "on-platform change reaches out and announces" — which matters enormously for the limits axis, because it replaces N synchronous callouts (bounded by the 100-callout, 120-second cumulative timeout ceiling) with one durable, asynchronous stream that off-platform infrastructure can consume at its own pace.

**External Services.** A way to bring an externally hosted API's schema *into* Salesforce declaratively — you register the external API's definition and Flow Builder or Apex can then invoke it as if it were a native action, without hand-writing the HTTP callout plumbing every time. This is the "extend" pattern pointed outward: business logic that actually needs to run off-platform gets a clean, admin-visible seam to call out to.

**External Objects (via a connector framework Salesforce ships for this purpose).** A way to make data that physically lives in another system appear inside Salesforce's UI and reports as if it were a native object, fetched live rather than copied and stored. This is the right tool when the data's system of record must stay outside Salesforce — for cost, volume, or ownership reasons — but end users still need to see and act on it from inside their normal workflow, without the storage bill or staleness of copying it in.

**What's retired and must not be treated as an option:** **Salesforce Functions was retired on January 31, 2025.** If you're evaluating "run some elastic off-platform compute that Salesforce manages for me," that specific product is gone — do not present it as a live choice, and be suspicious of any older internal doc, blog post, or your own memory that still lists it as an option. The general shape of the need it addressed (elastic compute triggered from Salesforce) still exists as a need; it just has to be met with infrastructure you stand up and connect yourself now, via the APIs and events above.

---

```mermaid
flowchart TD
    Start["New feature to place"] --> Q1{"Is the work record-centric<br/>with a human-paced workflow?"}
    Q1 -->|No - heavy compute,<br/>streaming, or low-latency public traffic| Outside["Build outside the platform"]
    Q1 -->|Yes| Q2{"Does it fit inside per-transaction<br/>governor limits, even chunked async?"}
    Q2 -->|No, even chunked| Outside
    Q2 -->|Yes| Q3{"Does storing/serving this data<br/>on-platform make sense on cost<br/>and licensing?"}
    Q3 -->|No - large unstructured data,<br/>high-volume low-value rows| Split["Split: metadata on-platform,<br/>payload/system of record outside"]
    Q3 -->|Yes| Q4{"Should an admin be able to<br/>change this rule without a deploy?"}
    Q4 -->|Yes| Extend["Extend on-platform,<br/>declarative-first (Flow)"]
    Q4 -->|No, genuinely needs code| ExtendCode["Extend on-platform,<br/>Apex with sharing declared"]

    Outside --> Wire1{"How does off-platform<br/>reach in or Salesforce reach out?"}
    Wire1 -->|"Request/response,<br/>caller-initiated"| REST["REST or SOAP<br/>(pin to API 41.0+)"]
    Wire1 -->|"Salesforce announces<br/>a change, async"| Events["Platform Events /<br/>Change Data Capture"]

    Split --> Wire2{"Does the UI need to show<br/>the external data live?"}
    Wire2 -->|Yes, without copying it in| ExtObj["External Objects"]
    Wire2 -->|Salesforce calls out to it| ExtSvc["External Services"]

    style Outside fill:#f8d7da,color:#000
    style Split fill:#fff3cd,color:#000
    style Extend fill:#d4edda,color:#000
    style ExtendCode fill:#d4edda,color:#000
```

```mermaid
flowchart LR
    subgraph Already["Already retired - do not build against these"]
        A1["API versions<br/>21.0-30.0<br/>retired now"]
        A2["Salesforce Functions<br/>retired Jan 31, 2025"]
        A3["Workflow Rules /<br/>Process Builder<br/>EOL Dec 31, 2025<br/>(no bug fixes,<br/>still executes)"]
    end
    subgraph Upcoming["Dated - plan migration now"]
        B1["SOAP login&#40;&#41;<br/>API 31.0-64.0<br/>retires Summer '27"]
        B2["API versions<br/>31.0-40.0<br/>deprecated Summer '27"]
    end
    subgraph Future["Full retirement"]
        C1["API versions<br/>31.0-40.0<br/>fully retired<br/>Summer '28<br/>&#40;~June 1, 2028&#41;"]
    end
    subgraph Floor["Where you should already be"]
        D1["API 41.0+<br/>for any integration"]
        D2["OAuth / External<br/>Client Apps for auth"]
        D3["Flow Builder for<br/>new declarative work"]
    end

    A1 -.-> D1
    A2 -.-> Floor
    A3 -.-> D3
    B1 --> D2
    B2 --> C1
    B2 -.-> D1
```

```mermaid
sequenceDiagram
    participant SF as Salesforce org
    participant CDC as Change Data Capture
    participant PE as Platform Event bus
    participant Ext as Off-platform service

    Note over SF,Ext: Bad pattern - not shown - off-platform service<br/>polls or calls in per record, one callout each

    Note over SF,Ext: Better pattern - event-driven

    SF->>SF: Opportunity record updated
    SF->>CDC: Change captured automatically
    CDC->>PE: Change event published
    Ext->>PE: Subscribed, listening continuously
    PE-->>Ext: Change event delivered

    Ext->>Ext: Process change,<br/>update its own system of record

    Note over Ext,SF: If Ext needs to write back,<br/>it does one REST call, not one per source change

    Ext->>SF: REST callout, batched update
    SF-->>Ext: Response

    Note over SF,Ext: One durable async stream replaces<br/>many synchronous per-record callouts,<br/>respecting the 100-callout ceiling
```

---

## The workflow (copy this)

**Step 1: State the feature in one sentence, naming the actor and the trigger.**
"When a [role] does [action], the system should [outcome]." If you can't compress it to one sentence, you don't understand the feature well enough to place it yet.

**Step 2: Score the three axes explicitly.**
- **Grain:** Is this record-centric with human-paced workflow, or is it heavy compute / high-throughput streaming / low-latency public traffic / large unstructured data? Write one sentence per side.
- **Limits and cost:** Estimate the transaction shape — rows touched, queries run, CPU burned — even roughly. Does it fit under governor limits, including chunked into async jobs? Separately, estimate the storage and license cost of keeping the relevant data as Salesforce records.
- **Ownership and cadence:** Who needs to be able to change this rule tomorrow — an admin, or only a developer with a deploy pipeline? What happens to this feature when the org's API version moves forward three times this year?

**Step 3: Name where the axes agree and where they conflict.**
If all three point the same direction, state the placement and move on. If they conflict, write the conflict down explicitly — do not silently pick a side. "This is record-centric and admin-owned (favors on-platform) but the nightly volume blows through governor limits even chunked (favors outside)" is the sentence that earns your architecture review's trust.

**Step 4: Make the placement call — extend, integrate, or build outside.**
- **Extend**: the feature lives entirely on-platform. State whether it's declarative (Flow) or requires Apex, and if Apex, name the sharing mode explicitly.
- **Build outside**: the feature lives entirely off-platform. Name what triggers it from Salesforce, if anything.
- **Split / integrate**: parts live in both places. Name exactly which data or logic lives where, and why the split falls where it does.

**Step 5: If there's a wire between platform and off-platform, name the integration surface and pin the version.**
Choose from REST/SOAP, Platform Events, Change Data Capture, External Services, External Objects. State the direction (caller-initiated vs. event-driven) and justify it against the limits axis — specifically, would a caller-initiated pattern blow through the callout ceiling that an event-driven pattern would avoid?

**Step 6: Check every integration choice against the retirement calendar.**
Any API reference gets pinned to 41.0 or later. Any SOAP login flow gets checked against the Summer '27 retirement of `login()` for versions 31.0–64.0, with OAuth / External Client Apps as the replacement. Any assumption that Salesforce Functions is available gets removed — it's been retired since January 31, 2025.

**Step 7: Write the one-page memo.**
This is the deliverable. Not a diagram, not a proof of concept — a page someone can read in three minutes and understand exactly what you decided and why.

---

## Produce the artifact

```
PLACEMENT MEMO
Feature: [One sentence: actor, trigger, outcome]
Author:  [Name]
Date:    [Date]
Status:  Proposed / Decided

## Axis Scoring

Grain:
  On-platform fit:  [record-centric / human-paced workflow reasons, if any]
  Off-platform pull: [heavy compute / streaming / low-latency / unstructured data reasons, if any]
  Verdict: [Fits platform grain / Does not fit / Mixed]

Limits and cost:
  Estimated transaction shape: [rows touched, queries, CPU - even rough numbers]
  Fits under governor limits (chunked async if needed)? [Yes/No, with the ceiling that binds]
  Storage/license cost of keeping this on-platform: [rough estimate + reasoning]
  Verdict: [Affordable on-platform / Not affordable / Affordable only if X]

Ownership and cadence:
  Who needs to change this rule without engineering? [admin / nobody / describe]
  What happens when the org's API version advances past this component's pinned version?
  [Name any behavior that could silently change, referencing the v67 user-mode
   precedent if the feature touches Apex data access]
  Verdict: [Admin-owned declarative fits / Requires code and accepts that tradeoff]

## Where the Axes Agree / Conflict

[One paragraph. If they agree, say so plainly. If they conflict, name the
conflicting axes and which one you weighted more heavily, and why.]

## Placement Decision

Choice: Extend / Build Outside / Split

[If Split: name exactly what lives where.]

Rationale (2-3 sentences tied directly to the axis scoring above):
[...]

## Integration Surface (if Split or Build Outside)

Surface chosen: REST / SOAP / Platform Events / Change Data Capture /
                 External Services / External Objects

Direction: Caller-initiated (request/response) / Event-driven (async)

Why this direction: [tie back to the limits axis - would the alternative
                      direction blow through a callout or transaction ceiling?]

API version floor: [must be 41.0+; state the actual version targeted]

Retirement calendar checked against:
  [ ] Not relying on API versions 21.0-30.0 (already retired)
  [ ] Not relying on API versions 31.0-40.0 without a migration plan
      before Summer '28 full retirement
  [ ] Not using SOAP login() on versions 31.0-64.0 without a plan to move
      to OAuth / External Client Apps before Summer '27
  [ ] Not assuming Salesforce Functions is available (retired Jan 31, 2025)
  [ ] New declarative automation uses Flow Builder, not Workflow Rules or
      Process Builder (both end-of-support Dec 31, 2025)

## Rejected Alternative

[Name the placement you did NOT choose and the threshold at which it
 would have won. See the exercise below - this section is not optional.]

## Reviewed by
[Names, dates]
```

---

## Pitfalls

**Pitfall: Scoring only the grain axis and skipping limits and ownership.**
The tell: the memo says "this is record-centric, so it belongs on Salesforce" and stops there. Six months later the nightly batch job that seemed fine in testing starts hitting governor limits at production volume, or the "quick Apex fix" an admin can no longer touch becomes a standing bottleneck every time the business rule needs a tweak.
Fix: Score all three axes every time, even when one seems obviously decisive. The axis you skip is the one that bites.

**Pitfall: Treating governor limits as negotiable.**
The tell: a design assumes "we'll ask for an exception" or "we'll optimize it later" for a transaction shape that's already over the ceiling in the design phase.
Fix: Per-transaction limits are not adjustable — they are the architecture, not a suggestion. If the design doesn't fit under them (including chunked into async work), the design is wrong, not the limit.

**Pitfall: Naming Salesforce Functions as an off-platform compute option.**
The tell: an architecture diagram or memo references "spin up a Function" for elastic compute triggered from Salesforce. This product was retired January 31, 2025. If this appears in your memo, it's either stale institutional memory or a copy-pasted old diagram.
Fix: Name the actual need (elastic compute reachable from Salesforce) and solve it with infrastructure you stand up and connect via REST, Platform Events, or CDC — not with a retired product.

**Pitfall: Building a per-record callout integration where an event stream would fit.**
The tell: an off-platform service makes a synchronous REST callout for every single record change, and the integration starts failing intermittently once volume grows — because it's now competing for the 100-callout, 120-second cumulative timeout ceiling alongside everything else running in that transaction.
Fix: If the off-platform system needs to react to changes rather than drive them, prefer Platform Events or Change Data Capture. The event stream decouples volume growth from the synchronous callout ceiling.

**Pitfall: Pinning an integration to an old API version without checking the retirement calendar.**
The tell: an integration was written against whatever API version was current at the time and nobody has revisited it since. It's quietly sitting on a version in the 31.0–40.0 range, unaware that range is deprecated in Summer '27 and fully retired by roughly June 1, 2028.
Fix: Any integration touching the REST or SOAP API states its pinned version explicitly in the memo and checks it against 41.0 as the floor. Put a calendar reminder ahead of Summer '27 for anything still on SOAP `login()`.

**Pitfall: Choosing "build outside" purely because the team prefers a different language.**
The tell: the axis scoring is thin, but the memo's actual driving force is "the team is more comfortable in [language]." Team comfort is real and worth naming, but it is not one of the three axes, and dressing it up as a limits or grain argument makes the memo dishonest to the next reader.
Fix: If team familiarity is genuinely the deciding factor, name it explicitly as its own line, separate from the axis scoring, so a future reader can tell the difference between "the architecture demanded this" and "the team preferred this."

**Pitfall: Writing the memo after the code, not before.**
The tell: the placement memo shows up as documentation of a decision that was already implemented, with the axis scoring reverse-engineered to justify what got built.
Fix: The whole value of this exercise is forcing the decision before the first line of code. A memo written after the fact is a rationalization, not a decision record.

---

## Terms used

- **Grain** — the shape of the work being placed: record-centric and human-paced (fits Salesforce) versus heavy compute, high-throughput streaming, low-latency public traffic, or large unstructured data (does not fit).
- **Governor limit ceiling** — the fixed, non-adjustable per-transaction resource budget (SOQL queries, DML rows, CPU time, callouts, etc.) that bounds what any single Salesforce transaction can do; an architectural constraint, not a request-based quota.
- **Version-pinned metadata** — the property that each Apex class, trigger, or LWC bundle declares its own API version, so a behavior change tied to a new platform version only takes effect for a component once that component's declared version is bumped.
- **External Services** — a declarative mechanism for registering an externally hosted API's schema inside Salesforce so Flow Builder or Apex can invoke it as a native-feeling action, without hand-writing callout plumbing.
- **External Objects** — objects that surface data physically stored in another system inside Salesforce's UI and reports as if native, fetched live rather than copied in, via a connector framework built for this purpose.
- **Platform Events** — a custom, developer-defined event stream that Salesforce publishes on, which off-platform (or on-platform) subscribers can consume asynchronously instead of being polled or called synchronously.
- **Change Data Capture (CDC)** — an automatic change-notification stream for standard and custom objects, publishing an event whenever a tracked record changes, without requiring a custom event definition.
- **API version floor** — the minimum REST/SOAP API version an integration should target to avoid relying on versions that are already retired or scheduled for retirement.
- **Salesforce Functions** — a retired (as of January 31, 2025) product that offered elastic, Salesforce-managed off-platform compute; not an available option for new designs.
- **Placement decision** — the architect-level call of whether a feature lives entirely on-platform (extend), entirely off-platform (build outside), or is split between the two (integrate), driven by the grain, limits/cost, and ownership/cadence axes.

---

## Going deeper

**Read:** The Apex Developer Guide's governor limits page and the Large Data Volumes best-practices documentation are the two references worth rereading with an architecture hat on rather than a coding hat — they were both cited across this guide (L05, L06) and this lesson is where their numbers turn into placement decisions rather than coding constraints.

**Read:** Salesforce's own release notes and developer blog for each seasonal release are the only reliable way to track the retirement calendar going forward — deprecation and retirement dates move, and a study guide is a snapshot, not a subscription. Before relying on any version-floor number from this lesson in a real design, verify it against the current release notes.

**Practice — the exercise this lesson is built around:** Take a feature you've actually built, or one you're currently deciding how to build, and write the full placement memo above. Do not skip the "Rejected Alternative" section. For whichever placement you chose, name the alternative you didn't pick, and then answer honestly: at what threshold — what transaction volume, what latency requirement, what admin-ownership need — would that rejected alternative have been the right call instead? If you can't name a threshold, you haven't actually tested your decision against the axes; you've just described what you already felt like building.

**Bridge to the whole guide:** L01 through L09 taught you what the platform is and how to work within it — the runtime, the schema, the automation tools, Apex, the limits, the queries, the security model, the UI layer, and the release pipeline. This lesson is the one where none of that is a given. Every fact from the earlier lessons becomes an input to a single judgment call: does this belong here at all? That question, asked honestly and answered in writing before the first line of code, is what separates an engineer who knows the platform from an architect who knows when not to use it.
