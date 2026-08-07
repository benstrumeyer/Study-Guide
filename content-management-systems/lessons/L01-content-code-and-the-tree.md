# Content, Code, and the Tree

> What a CMS is for, who it serves, and the page tree as filing cabinet, URL structure and permission boundary all at once.

**Tier:** Beginner
**Lesson handle:** content-management-systems/L01-content-code-and-the-tree

## Intuition

Picture a magazine. Two very different kinds of work go into every issue. Someone designs the layout grid, the typefaces, the way a feature article wraps around its photos, the template that every "Q&A" column will follow from now on. That work happens on a slow cycle — a redesign might happen once a year. And someone else writes this month's actual articles, picks this month's actual photos, and slots them into that grid by Thursday's deadline. That work happens every week, sometimes every day.

If those two jobs were welded together — if writing an article meant redesigning the page it sits on — the magazine would publish four times a year instead of fifty-two. It doesn't, because the layout system and the content are separate things that snap together. The designer builds a container once. The writer fills a fresh one every week without touching the container at all.

A CMS exists to be that separation, for a website instead of a magazine. Developers build templates, components and behavior — the container — on an engineering cycle measured in sprints. Editors write copy, upload images and assemble pages — the content — on a cycle measured in hours. A CMS is the machine that lets both of those happen without either team waiting on the other. That's the entire value proposition. Every argument you'll have later in your career about headless versus coupled, about content modelling, about caching strategy, is really a downstream argument about how well a given system protects that separation.

The second piece of intuition is about filing. Imagine you've just been handed a filing cabinet and told to organize every document your company will ever produce. You'd probably build folders and subfolders — a hierarchy. "Products" contains "Shoes" contains "Running Shoes." That hierarchy does more than help you find things later. If your company mails physical addresses that mirror the folder path (like a library call number), the hierarchy *is* your addressing scheme. And if only the Shoes team is allowed to open the Shoes folder, the hierarchy *is* your access control. One filing cabinet, three unrelated jobs, because the folder structure was the closest thing at hand for all three. That's exactly the situation a CMS's **page tree** is in, and noticing that it's secretly doing three unrelated jobs at once is the single most useful insight in this entire rung.

## What's actually happening

### Two teams, two cadences, one seam

Before there was a CMS, there was a codebase. If your homepage's headline text lived inside an HTML file, or inside a component's source code, changing that headline meant: someone edits a file, someone reviews the change, a build runs, a deploy happens, the new version goes live. That's a completely reasonable process for a bug fix. It is a completely unreasonable process for "swap out this week's promotional banner."

A CMS's whole job is to pull that piece of the problem — "text and media that change often, edited by people who aren't writing code" — out of the deploy pipeline entirely, and give it its own storage, its own editing interface, and its own much faster release mechanism: a publish button instead of a deploy.

That gives you (at minimum) two kinds of actor in the system, each shipping something different, on a different clock:

- **Developers** ship templates, components, business logic and integrations. Their release unit is a deployment. Their change lives in source control, gets reviewed as a diff, and reaches production through a build pipeline.
- **Editors** ship content — pages, copy, images, structured entries. Their release unit is a publish. Their change lives in the content store, and reaches production the moment someone with permission clicks the button.

```mermaid
flowchart LR
    subgraph EngCycle["Engineering cadence — sprints"]
        D1["Developer writes<br/>a template/component"] --> D2["Code review"] --> D3["CI build"] --> D4["Deploy"]
    end
    subgraph EditCycle["Editorial cadence — hours"]
        E1["Editor writes<br/>a page/entry"] --> E2["Draft saved"] --> E3["Publish click"]
    end
    D4 -.->|"template becomes available<br/>for editors to use"| E1
    E3 -->|"served through the<br/>same template"| U["Live site"]
    D4 -->|"template code is what<br/>renders published content"| U
```

Notice the shape of that diagram: the two lanes barely touch. A developer ships a template once; from then on, dozens of editors reuse it hundreds of times without ever asking a developer for anything. That's the payoff. The moment those two lanes start touching more often than "developer publishes a template, editor reuses it," something has gone wrong — usually because content has crept into code, which is the next idea.

### Content is not its presentation

Here's a trap that every beginner (and plenty of experienced engineers) falls into: it is *technically possible* to hardcode a headline directly into a template — write the string `"Welcome to Acme Corp"` right there in the component. It'll work. It'll even look identical to the CMS-driven version on day one.

It is also a quiet betrayal of the entire reason you brought a CMS into the project. The moment that headline lives in a source file, changing it again requires a code change, a review, a build, a deploy — exactly the slow path a CMS exists to avoid. You've re-welded the two cadences back together, one string at a time, and you often won't notice you've done it until an editor asks "why can't I just change this myself?" and the honest answer is "because a developer typed it into a template instead of putting it in the content store."

The rule to internalize: **a content item is data. A template is code that renders data.** They are stored differently, owned by different people, and change at different speeds, and that difference has to be preserved all the way down. A field editors can genuinely edit belongs in the content model. A decision about *how* that field gets laid out, styled and composed with other fields belongs in the template. When you catch yourself typing user-facing words directly into a `.cshtml`, a React component, or any other template file, that's the smell — stop and ask whether that string should have been a content property instead.

This matters because it's the test you'll apply for the rest of this guide. Rung 2 formalizes *how* content gets modelled as typed properties. Rung 5 formalizes *what happens when you get the boundary wrong* — content that's technically stored in the CMS but modelled so loosely (dumped into one giant rich-text field) that it might as well be hardcoded, because no second consumer can use it. Both of those problems are variations on this same rung-1 idea: keep the line between data and presentation real, or the CMS stops earning its keep.

### The page tree, doing three jobs at once

Nearly every traditional CMS organizes content as a **tree**: a root node, sections beneath it, pages beneath those, sometimes media and reusable blocks living in trees of their own. Before asking whether that's a good idea, it's worth being honest about *why* it's there, because the tree is quietly wearing three different hats, and most of the friction editors and developers feel around it comes from those three hats not fitting the same head.

**Hat one: the editors' filing cabinet.** A tree is how humans navigate anything with more than a handful of items — nobody wants a flat list of four thousand pages in one screen. "Products → Footwear → Running Shoes → Trail Runners" is a mental map an editor can hold in their head and use to find things, move things, and reason about what belongs near what.

**Hat two: the URL structure.** In a lot of CMS setups, a page's position in the tree directly determines its address — the page living under Products → Footwear → Running Shoes ends up served at a path that mirrors that route. Convenient, because you get free, predictable, human-readable URLs with zero extra configuration. Also dangerous, because now a purely organizational decision (should Trail Runners live under Running Shoes, or be its own top-level section?) has SEO and broken-link consequences the moment someone reorganizes.

**Hat three: the permission boundary.** Access control is very often applied at the tree level too — "the Marketing team can edit anything under /Products, the Legal team can edit anything under /Compliance." That's administratively convenient: grant a permission once on a folder, and everything under it inherits the rule, the same way file-system permissions cascade down a directory tree.

```mermaid
flowchart TD
    Root["Root"] --> Products["Products"]
    Root --> Compliance["Compliance"]
    Products --> Footwear["Footwear"]
    Footwear --> Running["Running Shoes"]
    Footwear --> Hiking["Hiking Boots"]
    Compliance --> Privacy["Privacy Policy"]

    Running -. "1. Navigation:<br/>editors browse and find things here" .-> Note1["Filing cabinet"]
    Running -. "2. Address:<br/>often becomes /products/footwear/running-shoes" .-> Note2["URL structure"]
    Footwear -. "3. Access:<br/>Marketing role can edit everything under here" .-> Note3["Permission boundary"]

    classDef note fill:transparent,stroke-dasharray: 3 3
    class Note1,Note2,Note3 note
```

Once you see the tree as three jobs stacked on one structure, a lot of otherwise-confusing project friction resolves instantly. Marketing wants Trail Runners to live under a flashy new top-level "Adventure" section for navigation reasons — but moving it there would also change its URL (breaking every inbound link and every search-engine ranking it earned) and might also change who's allowed to edit it (because permissions were granted on the old branch, not the new one). Three legitimate, independent goals — good navigation, stable URLs, sane permissions — are all pulling on the same lever, and the lever can only be in one position at a time. That's not a bug in any particular CMS; it's an inherent tension in using one hierarchy to answer three different questions. Recognizing that these are three separable concerns wearing one costume — rather than treating tree reorganization as a purely cosmetic, low-stakes move — is the rung-1 insight that keeps paying off; rung 5 revisits it once you're modelling data properly instead of just pages.

### Two environments, in the logical sense

The last idea at this rung is easy to miss because in a lot of small CMS setups it's invisible: there are always at least *two* environments, in a logical sense, even when there's only one deployed application.

One is the **authoring surface** — where an editor logs in, sees drafts, sees unpublished work, sees content that isn't ready for the public yet. The other is the **delivery surface** — what an anonymous visitor gets when they type your URL into a browser, which must never include anything unpublished. Even a CMS that runs as a single deployed web application, with editors and visitors hitting the exact same server, is still logically drawing that line every request — checking "is this the editor, authenticated, allowed to see drafts? Or is this the public, who may only ever see what's published?"

Whether that logical split stays inside one application (what later rungs call **coupled**) or gets pulled apart into two separate systems talking over an API (**headless**) is a real architectural decision, and it's the entire subject of rung 6 and the deciding question of rung 10. At this rung, the only thing to internalize is that the split *exists* regardless of which way you build it — every CMS, on some level, is answering "who is asking, and how much of the content store are they allowed to see" — and that question doesn't go away just because you haven't drawn a second box on the architecture diagram yet.

## The workflow (copy this)

This is the loop you're about to run by hand, and it's worth walking through once in prose before you touch a keyboard, because each step maps onto one of the ideas above.

1. **Open the editing UI of any CMS you have access to** (or spin up a free trial/local instance of one — this rung doesn't require a specific vendor). Find wherever it lets you create a new page or content item.
2. **Create a page.** Notice what you're offered: a form with fields (title, maybe a body, maybe an image slot). That form is a rendering of a content type — you're about to meet that idea properly at rung 2, but for now just notice that the fields are pre-defined, not freeform.
3. **Look at where the page landed.** Most editing UIs show you a tree or a hierarchical list. Find your new page in it. Ask: did you get to choose its position, or was it placed automatically under wherever you were standing when you clicked "new"?
4. **Save it as a draft, without publishing.** If the CMS gives you a preview option, use it. Notice: you (the logged-in editor) can see it. Now, in a private/incognito browser window, try to load the same URL as an anonymous visitor. It should not be there. That gap is the authoring/delivery split from the section above, made concrete.
5. **Publish it.** Then load that same incognito URL again. It should now resolve.
6. **View it live**, and specifically look at its URL. Does the path mirror the tree position you noticed in step 3? Many systems will say yes.
7. **Now write half a page** — a handful of paragraphs is plenty — naming every actor you just watched operate in that loop, and what each one owned:
   - Who defined the fields on the form you filled in, and when (before you ever opened the editor, presumably a developer, on the engineering cadence)?
   - Who decided where your page belongs in the tree, and was that a navigation decision, a URL decision, a permissions decision, or (be honest) all three tangled together?
   - What separated "I can see this" from "the public can see this," and where in the system do you think that check actually happens?
   - If you had changed the *template* instead of the *content* — say, wanted the headline to render in a different font — would that have been possible from inside the editing UI at all? If not, why not, and what does that tell you about which cadence owns that decision?

## Produce the artifact

The deliverable for this rung is exactly what step 7 above asked for: **a published page, and half a page of prose naming every actor in the create-publish-view loop and what each one owns.**

A strong artifact does two things a weak one won't. First, it names actors precisely — not "the CMS did it," but "the delivery path's route resolver mapped the tree position to a URL" or "the authoring surface's session check gated draft visibility." Vague actor names usually mean you watched the behavior but didn't yet form a mental model of why it happened. Second, it explicitly calls out at least one place where the tree was doing more than one job — even if in your particular test CMS the tension didn't visibly bite, you should be able to say "if I moved this page, it would also have changed its URL, and possibly its permissions, and here's why."

If you can also answer "what would happen to this page if I removed the CMS and hardcoded it into a template instead" — even hypothetically — you've internalized the core argument of this whole rung, and you're ready for rung 2, where the content type itself (not just the tree position) becomes the thing you design.

## Pitfalls

**Treating the tree as "just navigation."** The most common beginner mistake is assuming a tree reorganization is a cosmetic, editorial-only decision — "let's just move this page, it'll look nicer in the menu." In many systems that move silently changes the URL (breaking bookmarks, inbound links and search rankings) and can change who is allowed to edit the page (if permissions were granted per-branch). Always ask, before moving anything in a real project: does this tree also define URLs here? Does it also define permissions here? The answer varies by system and even by configuration within a system — never assume.

**Putting user-facing copy into a template "just this once."** It always starts as a one-off — a hardcoded label, a hardcoded price, a hardcoded disclaimer — and it always metastasizes, because the next developer copies the pattern they see. Every hardcoded string is a small, silent reintroduction of the coupling the CMS exists to remove, and it's invisible until an editor asks to change it and discovers they can't.

**Confusing "draft" with "private" in the wrong direction.** A genuinely common and expensive real-world bug: assuming that because a page *looks* unpublished in the editing UI, it's actually unreachable. Depending on the system and its configuration, unpublished content can sometimes be reachable by a guessed or leaked URL if the delivery path's authorization check isn't as strict as you assumed. Don't take "the button says Draft" as proof of unreachability — verify it the way step 4 above does, from an anonymous, unauthenticated vantage point.

**Assuming one CMS's tree behavior generalizes to all CMSs.** Some systems tie URL and permissions to the tree tightly; others deliberately decouple them (a page's tree position is purely organizational, and URL and permissions are configured independently). Neither design is "the" correct one — they're different answers to the same three-jobs tension described above. Don't walk away from one vendor's defaults assuming they're universal law; verify against whichever system you're actually building on.

**Skipping straight to "which CMS should I use."** It's tempting, this early, to jump to comparing products. Resist it. Every product-level argument later in this guide (rung 6 onward) is downstream of the actor model and the tree tensions covered here. A vendor comparison made without this foundation tends to compare feature checklists instead of understanding what the features are actually for.

## Terms used

- **Content management system (CMS)** — a system that decouples the editorial release cadence (publishing content) from the engineering release cadence (deploying code), so that people who aren't engineers can change words, images and page composition without a code deployment.
- **Content item** — a single piece of managed content: a page, an article, a media asset, or any other discrete thing an editor creates and publishes.
- **Content type** — the definition of what fields a kind of content item has. Introduced properly at rung 2; at this rung, just notice that the editing form you filled in was shaped by one.
- **Template** — the code that takes a content item's data and renders it as a page, a component, or any other output. Owned and changed on the engineering cadence.
- **Page tree** — the hierarchical structure most CMSs use to organize content: a root, sections beneath it, pages beneath those. Frequently doubles as URL structure and as the boundary permissions are applied against.
- **Draft** — a saved but unpublished version of a content item, visible to authorized editors and not to the public.
- **Publish** — the act of making a specific version of a content item the one the public delivery path serves.
- **Authoring surface** — the logical (and sometimes physical) part of the system where editors work with drafts and unpublished content.
- **Delivery surface** — the logical (and sometimes physical) part of the system that serves published content to the public.
- **Coupled CMS** — an architecture where the authoring surface and the delivery surface are the same application. Covered in depth at rung 6.
- **Headless CMS** — an architecture where content is stored and served over an API, and a separate application owns rendering. Covered in depth at rung 6.

## Going deeper

This rung set up the vocabulary — content item, content type, template, tree, publish — and the actor model (who ships what, on what cadence) that every later rung leans on. From here, the ladder moves in two directions at once: first *what the platform gives you* by default, then *what you're responsible for modelling and owning yourself*.

- [Content Types as Code](./L02-content-types-as-code.md) takes the content type you only glimpsed here (the shape behind the editing form) and makes it the central object: a class whose properties are simultaneously the storage schema, the template contract, and the editor UI.
- [Blocks, Composition, and the Editing Surface](./L03-blocks-composition-and-the-editing-surface.md) revisits the fixed-form problem — what happens once a single page type stops being flexible enough — and introduces composition as the fix.
- [Content Modelling as Data Modelling](./L05-content-modelling-as-data-modelling.md) is where the tree's "three jobs at once" tension gets its real resolution: modelling things instead of pages.
- [Headless and the Delivery Contract](./L06-headless-and-the-delivery-contract.md) is where the "two environments in the logical sense" idea from this rung becomes an explicit, consequential architectural choice, coupled versus headless, with a defining idea for each major product in the space.
- For the guide's full route and how these ten rungs fit together, see [../_index.md](../_index.md) and [../concepts.md](../concepts.md).
