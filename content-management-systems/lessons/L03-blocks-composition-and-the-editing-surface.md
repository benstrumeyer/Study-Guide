# Blocks, Composition, and the Editing Surface

> Moving from fixed page forms to editor-assembled components: blocks, content areas, the shared-versus-local decision, and the editing surface as a deliverable.

**Tier:** Novice
**Lesson handle:** content-management-systems/L03-blocks-composition-and-the-editing-surface

## Intuition

Picture two ways of building a bedroom. The first way, a contractor pours the layout in concrete: bed goes here, dresser goes there, window seat bolted to that wall. It looks great in the show home. Then the homeowner moves in, decides the bed should face the other way, and discovers that "moving the bed" now means hiring the contractor back, because the floor itself was shaped around this one arrangement. The second way, the contractor gives the homeowner a set of well-built, self-contained pieces — a bed frame, a dresser, a bookshelf — each one finished on every visible side, each one capable of standing anywhere in the room. The homeowner rearranges the furniture whenever they like. Nobody calls the contractor to swap the dresser and the bookshelf.

Rung 2 built the concrete floor plan. A content type with five typed properties — hero image here, body copy there, call-to-action fixed at the bottom — is a page shape that a developer decided once, in code, and an editor fills in forever after. It works exactly as long as the page's shape never needs to change. The moment marketing wants the call-to-action *above* the two columns instead of below them, or wants three testimonials on this page and none on that one, the fixed form breaks, and the fix is a code change and a deployment — which is precisely the coupling the whole category of CMS exists to remove (rung 1's entire thesis).

This lesson is about giving the editor furniture instead of a floor plan. A **block** is a self-contained, reusable content unit — its own type, its own fields, its own preview, finished on every visible side. A **content area** is a property that holds an ordered list of blocks, the "room" the editor arranges furniture in. The page type stops declaring "a hero, then two columns, then a CTA" and starts declaring "a hero, then whatever the editor assembles here." Layout — within the bounds the developer designed for — becomes an editorial decision instead of an engineering one.

There is a second, quieter idea buried in that shift, and it is the one that actually separates a working component system from a support-ticket generator: some furniture should be *the same piece* wherever it appears, and some furniture should be a *different piece that merely looks the same*. A dresser you buy once and move between rooms is one object — repaint it, and every room sees the new color. A dresser you buy new for each room is many objects that happen to look identical today — repaint one, and only that room changes, and the other three still have the old color until someone remembers to repaint them too. Neither choice is wrong. Confusing which one you have is what generates the 2pm Slack message: "I changed the promo banner and it updated everywhere, that wasn't supposed to happen" — or its mirror image, "I changed the promo banner and nothing updated, why do I have to do this forty times."

## What's actually happening

### From fixed form to assembled surface

Rung 2 left you with a content type shaped like this, conceptually — a class with typed properties, each one a fixed slot:

```
PageType: LandingPage
  HeroImage        : media reference
  HeroHeading       : string
  BodyCopy          : rich text
  CallToActionText  : string
  CallToActionLink  : link
```

That is one specific arrangement of furniture, bolted to the floor. Suppose the business has three landing page types that are all "near-identical" the way the concepts handle for this rung describes: a product launch page, an event page, and a partner page, each hand-built with its own fixed set of properties because each was commissioned as a separate project. They share perhaps 80% of their shape — a hero, some body content, a call to action — and differ in the last 20%: the event page needs a date and location, the partner page needs a logo grid. Because each was modeled as its own rigid content type, that 80% overlap was implemented three separate times, and a change to "how heroes work" is now three separate changes, made by three separate people, at three separate times, guaranteed eventually to drift.

The composition move collapses this into one page type plus a set of blocks:

```
PageType: Page
  ContentArea : ordered list of blocks   <- the assembled surface

Block: HeroBlock
  Image   : media reference
  Heading : string

Block: RichTextBlock
  Body : rich text

Block: CallToActionBlock
  Text : string
  Link : link

Block: EventDetailsBlock
  Date     : date
  Location : string

Block: LogoGridBlock
  Logos : list of media references
```

Now the product launch page, the event page, and the partner page are the *same* page type. Each editor assembles a different sequence of blocks into the content area: launch page gets Hero, RichText, CallToAction; event page gets Hero, EventDetails, RichText, CallToAction; partner page gets Hero, LogoGrid, CallToAction. The 80% that was shared is now shared in one place — one `HeroBlock` definition, one `CallToActionBlock` definition — and the 20% that differs is expressed by *which blocks are present*, not by three separately maintained content types.

```mermaid
flowchart TD
    subgraph Before["Before: three rigid content types"]
        P1["LaunchPage type<br/>(hero + body + CTA fields, fixed)"]
        P2["EventPage type<br/>(hero + date + body + CTA fields, fixed)"]
        P3["PartnerPage type<br/>(hero + logos + CTA fields, fixed)"]
    end
    subgraph After["After: one page type, composed"]
        PG["Page type<br/>(single ContentArea property)"]
        PG --> CA["Content area<br/>(ordered list of blocks)"]
        CA --> B1["HeroBlock"]
        CA --> B2["RichTextBlock"]
        CA --> B3["EventDetailsBlock"]
        CA --> B4["LogoGridBlock"]
        CA --> B5["CallToActionBlock"]
    end
    Before -. "refactor: extract the<br/>overlapping 80% into blocks" .-> After
```

Notice what this diagram is *not* claiming: it is not claiming layout freedom is unlimited. A content area still has a shape a developer designed — which block types are allowed in it, how many, in what rendering context. The editor is arranging furniture inside a room the contractor built; they are not moving load-bearing walls. That boundary is itself a design decision you make on purpose (more on this in Pitfalls), and it is what keeps "editors can assemble pages" from sliding into "editors can build anything, including things that break."

### The shared-versus-local decision

Once blocks exist as reusable units, a new question appears that fixed-form content types never had to answer: when an editor drops a block into a content area, are they placing a **reference to one shared instance**, or creating a **new instance owned by that page**?

This is not a small implementation detail — it is the single most consequential judgment call at this rung, because the two choices behave identically at the moment of creation and completely differently at the moment of the next edit.

A **shared block** exists once, independent of any page, and content areas hold pointers to it. Edit the shared block, and every page that references it updates simultaneously, because there was only ever one object. This is exactly right for things that are conceptually singular even though they appear in many places: a site-wide promo banner, a legal disclaimer, a "we're hiring" callout that should say the same thing everywhere it shows up. It is exactly wrong for things that merely started out looking similar: page-specific testimonial copy, a hero image tailored to one campaign. If forty product pages each got a "buy now" block by copying a shared instance, and one editor tweaks the shared block's price to fix *this* product, all forty pages just changed price — including the thirty-nine where that was catastrophically wrong.

A **local (owned) block** is created fresh, scoped to the page that holds it. It has no life outside that page; editing it touches nothing else. This is exactly right for the one-off case — this page's particular headline, this page's particular CTA copy — and exactly wrong when the same offer or the same disclaimer needs to be updated consistently across many pages, because now the "update" is actually forty separate manual edits, made by forty separate acts of remembering, with the near-certainty that at least one page gets missed and now silently disagrees with the other thirty-nine.

```mermaid
flowchart LR
    subgraph Shared["Shared block: one object, many pointers"]
        SB["PromoBlock instance #7<br/>(the one and only copy)"]
        PA1["Page: Home"] -->|references| SB
        PA2["Page: Pricing"] -->|references| SB
        PA3["Page: Blog index"] -->|references| SB
        SB -. "edit here" .-> Note1["...changes on all three pages<br/>at once, no republish needed<br/>on the other two"]
    end
    subgraph Local["Local block: one object per page"]
        LB1["CTABlock instance<br/>(owned by Home)"]
        LB2["CTABlock instance<br/>(owned by Pricing)"]
        LB3["CTABlock instance<br/>(owned by Blog index)"]
        PB1["Page: Home"] --> LB1
        PB2["Page: Pricing"] --> LB2
        PB3["Page: Blog index"] --> LB3
        LB1 -. "edit here" .-> Note2["...changes only Home.<br/>Pricing and Blog index<br/>are untouched"]
    end
```

The reason every CMS project generates support tickets from this exact confusion is that, visually, in the editing UI, a shared block and a local block can look almost identical — a box with the same fields, sitting in the same content area, rendering the same way. The difference is invisible until the *second* edit, by which point the wrong choice was made weeks ago and is now propagated across however many pages picked it up in between. A CMS that does not make "this is shared" visually distinct from "this is yours alone" — a badge, an icon, a different border, a warning on the edit form — is handing editors a loaded footgun with the safety filed off. Making that distinction legible in the UI is real design work, not a nicety, and it belongs on the same checklist as the content model itself.

### The editing surface is a deliverable

Here is the idea this rung adds that rung 2 did not need: once content is assembled rather than filled into a fixed form, *how the assembly experience feels* becomes part of what you are building, not an afterthought the platform handles for free.

In a fixed-form world, the editor's job is narrow: open the form, type into labeled boxes, save. There is not much surface area for the experience to go wrong. In a composed world, the editor's job is closer to a small design task: pick a block, drop it into the content area, decide where it goes relative to the other blocks, see roughly how it will look, possibly move it, possibly nest it inside a layout block that itself holds other blocks. That is a genuinely different cognitive load, and the tooling around it — drag-and-drop ordering, in-context preview, clear affordances for "this block is shared, editing it here changes it everywhere" — is not a UI skin painted over the content model. It *is* part of the content model's contract with its users, in the same way that a well-designed form field (rung 2's "field ergonomics are correctness") is part of the model's contract.

Concretely: a block that renders perfectly on the published site but shows up as an unlabeled gray rectangle inside the assembly tool, indistinguishable from every other unlabeled gray rectangle, is a broken block — even though nothing is technically wrong with its output. An editor who cannot tell a hero block from a testimonial block while assembling the page cannot do their job, regardless of how correct the eventual HTML is. Coupled CMS platforms in this space generally ship a visual, in-context assembly surface as the primary experience for exactly this reason — because once you've handed editors furniture instead of a floor plan, they need to be able to see the room while they're arranging it, not just fill out a form and hope. What that surface is named, and exactly which platform features power it, varies by vendor and by version; the durable lesson is the responsibility, not any one product's screen: **the assembly experience is something you design and test, the same way you design and test the rendered page.** A block preview that is illegible, an ordering interaction that is fiddly, a "shared vs. local" distinction that is invisible — these are defects with the same weight as a template bug, because they produce the same outcome: content that is wrong, shipped by an editor who could not tell.

## The workflow (copy this)

Use this sequence whenever you are extracting blocks out of existing rigid content types, or designing a content area from scratch.

1. **Collect the candidates.** Take the near-identical content types you have (or the single fixed-form type you're breaking apart) and lay their properties side by side in a table: one column per type, one row per property. Anything that appears in more than one type, doing the same job, is a block candidate.

2. **Name each block by what it *is*, not by where it currently sits.** `HeroBlock`, not `TopOfLaunchPageBlock`. A block named after its current location will feel wrong the first time someone reuses it somewhere else — and if it never gets reused, it probably didn't need to be a block.

3. **For every block candidate, ask the shared-versus-local question explicitly, and write the answer down.** Not "we'll figure it out later" — an actual decision, per block, recorded somewhere an editor or a future developer can find it. The test question: *if I edit this instance right now, do I want every page holding a copy of "the same" content to change, or only this one?* If you genuinely don't know, default to local — an accidental local block costs you forty manual edits later; an accidental shared block costs you forty pages silently wrong right now. Local fails safe.

4. **Decide the content area's shape before you build it.** Which block types are allowed in this content area? Is there a maximum count? Are there rendering-context constraints — a block designed for a full-width area will not necessarily make sense dropped into a narrow sidebar area. This is the "floor plan" boundary from the Intuition section: you are choosing what furniture is allowed in this room, not whether the room has furniture at all.

5. **Build each block so it is finished on every visible side.** It should render correctly in isolation (some other page might reuse it in a context you didn't anticipate), it should have a sensible empty/default state, and it should be visually identifiable inside the assembly tool — a distinct preview, not a generic gray box.

6. **Test the assembly experience itself, not just the rendered output.** Open the editing surface. Drop each block into the content area. Reorder them. Confirm you can visually tell a shared block from a local one at a glance. If you can't, that is a defect — fix the affordance before you consider the block done.

7. **Write down what breaks if the shared/local choice is wrong**, for each block, as a one-line note next to the decision from step 3. This forces you to actually reason about the failure mode instead of guessing, and it is the artifact for this rung.

## Produce the artifact

Take three near-identical page types — real ones from a project you know, or the `LaunchPage` / `EventPage` / `PartnerPage` example above if you don't have real ones handy — and produce two things.

**First, the refactor.** Write out the "before" (three separate rigid types, listing every property of each) and the "after" (one page type with a single content area, plus the block types you extracted). Follow the workflow above: name each block by what it is, and make sure every property that appeared in more than one original type now lives in exactly one block definition.

A minimal worked example, in pseudocode — deliberately generic, because the point is the shape of the decision, not any one vendor's exact class attributes:

```
// BEFORE — three rigid content types, ~80% overlapping shape

type LaunchPage:
    heroImage, heroHeading, bodyCopy, ctaText, ctaLink

type EventPage:
    heroImage, heroHeading, eventDate, eventLocation, bodyCopy, ctaText, ctaLink

type PartnerPage:
    heroImage, heroHeading, logoList, ctaText, ctaLink


// AFTER — one page type, composed from blocks

type Page:
    contentArea: ordered list of Block, allowed types = [
        HeroBlock, RichTextBlock, EventDetailsBlock,
        LogoGridBlock, CallToActionBlock
    ]

block HeroBlock:
    image, heading

block RichTextBlock:
    body

block EventDetailsBlock:
    date, location

block LogoGridBlock:
    logos: list of media reference

block CallToActionBlock:
    text, link
```

**Second, the shared/local table.** For every block you extracted, record the decision and its failure mode:

| Block | Shared or local | What breaks if you chose wrong |
|---|---|---|
| `HeroBlock` | Local | If made shared: editing one page's hero image would silently change the hero on every other page referencing "the same" instance — likely discovered only when a customer asks why the wrong campaign photo is on the partner page. |
| `CallToActionBlock` | Depends — a standard "Contact us" CTA reused verbatim across many pages is shared; a campaign-specific CTA with its own offer text is local. If every page gets a *local* instance by default: a company-wide message change (new phone number, new legal wording) becomes N manual edits instead of one, and at least one page gets missed. If every page gets a *shared* instance by default: a campaign's one-off discount code leaks onto every other page using "the same" CTA the moment someone edits it for their campaign. |
| `EventDetailsBlock` | Local | This one is inherently page-specific (each event has its own date/location); if it were ever made shared by accident, every event page would show the same date — the type of bug that looks like a scheduling system failure before anyone realizes it's a content-modeling mistake. |
| `LogoGridBlock` | Shared, if it represents "our current partner logos" as a single canonical list; local, if each page curates its own subset. If treated as shared when it should be local: a partner page that wanted to showcase only three specific logos instead shows the full company-wide grid, because there was only ever one `LogoGridBlock` instance and someone else edited it for a different page. |

The table is the deliverable, not the code. The code proves you can do the refactor; the table proves you can reason about the consequence of the choice, which is the actual skill this rung is teaching.

## Pitfalls

**Pitfall 1: Making everything shared "to be safe."** It feels conservative — one canonical version, no duplication — but it silently couples every page that uses that block to every other page that uses it. The failure mode is delayed: nothing looks wrong until the second team edits the "shared" instance for their own purposes and every other page using it changes underneath them. The fix is the explicit per-block question from the workflow, answered honestly, not defaulted.

**Pitfall 2: Making everything local "to be safe" in the other direction.** This avoids the coupling problem but reintroduces the exact duplication rung 2 and this rung both exist to eliminate: a legal disclaimer that must say the same thing everywhere now has to be edited in forty places by forty separate acts of remembering, and it will drift. If a content editor ever says "I have to update this in a bunch of places," that is the signal the block should have been shared from the start.

**Pitfall 3: An unconstrained content area.** "Editors can drop any block anywhere" sounds like maximum flexibility, but a content area with no rules about which block types belong, in what order, in what quantity, produces pages that are broken in ways only visible at render time — a full-width hero block dropped into a narrow sidebar area, three call-to-action blocks stacked back to back, a layout block nested fifteen levels inside itself. The content area needs the same deliberate constraint design as any other part of the schema; "flexible" is not free.

**Pitfall 4: Treating the editing surface as someone else's problem.** A block that is correct in its data shape and correct in its rendered HTML can still be unusable if it is illegible inside the assembly tool — an unlabeled box, a preview that doesn't update, no visual cue distinguishing it from a dozen other blocks that look the same at a glance. Nobody files a bug against "the block doesn't preview well," but editors quietly stop using it correctly, and the resulting content quality problem gets misdiagnosed as a training issue instead of the tooling defect it actually is.

**Pitfall 5: Forgetting that a block is a content type too.** Rung 2's warnings about content types apply unchanged to blocks: adding a property to a block does not backfill existing instances (every renderer must tolerate absence), and removing or renaming a property is destructive in the same way. Blocks are not a separate, lighter-weight category exempt from the discipline you already learned — they are content types that happen to live inside content areas instead of on their own page.

**Pitfall 6: Confusing "reusable block type" with "shared block instance."** These are two different axes and it's easy to conflate them. A block *type* (`HeroBlock`) being reusable just means the same definition can be dropped onto many pages, each getting its own instance — that's the normal, expected case, and it is not the same thing as a shared *instance* (one specific hero, referenced by many pages). Every block type is reusable by design; only some block instances should be shared. Mixing up these two ideas is exactly how "should this be shared or local" gets answered wrong — by reasoning about the type when the question is actually about the instance.

## Terms used

- **Block**: A reusable, self-contained content unit with its own type, its own fields, and its own rendering — designed to be composed into a page rather than filling a fixed slot on one specific page type.

- **Content area**: A property on a content type that holds an ordered list of blocks, rather than a single fixed value. It is what turns a page from a filled-in form into an assembled surface.

- **Composition**: The practice of building pages (or other content) by assembling smaller, independently defined units — blocks — rather than by declaring every field a page might need directly on the page's own content type.

- **Shared block (block reference)**: A block that exists as one instance, independent of any single page; content areas that use it hold a pointer to that one instance. Editing it changes every page that references it, simultaneously.

- **Local block (owned block)**: A block instance created fresh and scoped to the one page that holds it. Editing it affects only that page; it has no existence independent of its owning page.

- **Editing surface**: The tool an editor uses to assemble and preview content — placing blocks into content areas, reordering them, seeing an approximation of the rendered result. Treated as a deliverable in its own right, with its own correctness bar, not merely a byproduct of the content model.

- **Page-shaped model** *(forward reference, developed fully at rung 5)*: The failure pattern of modeling every distinct layout as its own rigid content type instead of extracting the genuinely shared structure into reusable pieces — the exact problem this rung's refactor corrects for pages, generalized in rung 5 to content modeling as a whole.

## Going deeper

**Read:** [../data-modeling/_index.md](../../data-modeling/_index.md) for the general discipline of extracting a shared structure out of near-duplicate shapes — the same "collapse the overlap, name the difference" move you did here for page types is a data-modeling move first and a CMS move second.

**Practice:** Take a real, live page from a site you use daily — a recipe site, a news homepage, a product page — and mentally decompose it into blocks the way you did in this lesson's artifact. For each block you identify, guess whether it's shared or local, and see if you can find evidence for your guess (does the same promo appear, verbatim, on multiple pages of the site right now? That's a strong signal it's shared).

**Practice:** Go back to the three-near-identical-types example from the artifact and deliberately get the shared/local call wrong for one block — make `CallToActionBlock` shared everywhere. Then simulate the failure: "edit" it for one page's campaign and trace, on paper, every other page that would silently change. This is cheaper to do on paper now than to discover in production later.

**Bridge to rung 4:** Blocks and content areas give you an assembled *page*, but they don't yet say anything about *when* that assembly becomes visible to the public, or what happens to the previous arrangement when an editor changes it. That's the content lifecycle — see [./L04-the-content-lifecycle.md](./L04-the-content-lifecycle.md) — where you'll find that a shared block has its own lifecycle independent of any page that references it, which is one more reason the shared/local distinction from this lesson matters: publishing a page and publishing a shared block it references are two different events, and getting that sequencing wrong is its own class of bug.
