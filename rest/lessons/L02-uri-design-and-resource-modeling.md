# URI Design and Resource Modeling
> **Predictable paths**: Good URIs are guessable — a reader who knows your conventions should be able to construct any path without consulting the docs.

**Tier:** Beginner  ·  **Lesson handle:** Design the full URI map for a small domain (a blog: posts, comments, authors, tags) on one page — list every collection and item path, mark which relationships are nested vs referenced, and justify each nesting decision in a phrase.

---

## Intuition

Think about a public library. Every shelf, row, and slot has a unique address — Fiction / G / row 3 / slot 12 — and the address tells you something about what lives there. You don't need to ask a librarian where thrillers are; the system is predictable enough that you can navigate it yourself.

REST URIs work the same way. A URI is an address for a resource. When your address system is consistent, a developer who has never read your docs can make a reasonable guess: "This API has `/posts`, so it probably also has `/posts/{id}`, and related comments might live under `/posts/{id}/comments`." When your address system is inconsistent — some resources are plural, some singular; some IDs are numeric, some are slugs; some actions are in the path, some are query parameters — every new endpoint requires a trip to the docs.

The goal of this lesson is to make you fluent in the conventions that produce predictable URIs, and to give you the judgment to know when nesting hierarchies help versus when they get in the way.

---

## What's actually happening

### Resources, not actions

A URI identifies a **resource** — a thing, not an operation. The operation is carried by the HTTP method (covered in L03). This distinction is what separates REST from older RPC-style designs.

Bad (action in the path):
```
POST /createPost
POST /deletePost?id=42
GET  /getCommentsByPost?postId=7
```

Good (resource in the path, action in the method):
```
POST   /posts
DELETE /posts/42
GET    /posts/7/comments
```

The first style keeps inventing new verbs. The second style says: "Here is the resource. The HTTP method tells you what to do with it."

### Collections and singletons

Every resource type appears in two forms:

- A **collection** — the set of all instances: `/posts`
- A **singleton** (item) — one specific instance: `/posts/42`

Collections respond to `GET` (list all), `POST` (create one). Singletons respond to `GET` (fetch one), `PUT`/`PATCH` (update), `DELETE` (remove). You will design both forms for every resource type in your API.

### Hierarchy: nesting vs. referencing

When resource B belongs to resource A, you have two choices:

1. **Nest** B under A in the path: `/posts/42/comments` — comment is identified via its parent post.
2. **Reference** A from B's representation: `/comments?post_id=42` — comment stands alone; the post relationship is a filter.

Neither is universally correct. The judgment call is: **does B have an independent identity, or does it only exist in the context of A?**

Comments on a blog post are a canonical case for nesting — a comment without a post has no meaning. User profiles, on the other hand, could be either: `/users/99/profile` (nested) or `/profiles/99` (standalone). If a profile can be surfaced independently — e.g. a public profile page — standalone is often cleaner.

```mermaid
flowchart TD
    Q{"Does B have<br/>independent identity<br/>apart from A?"}
    Q -->|"No, only meaningful<br/>attached to A"| NEST["Nest: /a/{id}/b"]
    Q -->|"Yes, can be<br/>addressed on its own"| REF["Reference: /b?a_id={id}"]
    NEST --> EX1["e.g. /posts/42/comments"]
    REF --> EX2["e.g. /profiles/99"]
```
*The nesting call comes down to one question: can B stand alone?*

A practical rule: nest one level deep when the child is strongly owned by the parent. Stop nesting when you reach two or three levels; beyond that, paths become unwieldy and the hierarchy starts leaking database join structure rather than domain meaning.

### The identifier: numeric ID vs. slug

A **slug** is a human-readable identifier derived from a name: `my-first-post` instead of `42`. Slugs appear in the wild on content platforms (Medium, Dev.to) because they are:

- Readable — `/posts/how-to-design-rest-apis` tells you what you're about to see.
- SEO-friendly — the path appears in search results.
- Stable (if you enforce uniqueness and immutability) — bookmarks survive database re-imports.

Numeric IDs are:
- Trivially unique and stable.
- Opaque — they don't reveal anything about the resource.
- Fast to generate and index.

For most internal or developer-facing APIs, numeric IDs are fine. For public-facing content APIs where discoverability matters, slugs (or UUIDs for privacy) are worth considering. The main hazard with slugs: if you allow them to change, you break every URL that referenced the old slug.

### Path vs. query parameters

The split rule:

- **Path parameters** identify a specific resource or collection: `/posts/42`, `/posts/42/comments/7`.
- **Query parameters** filter, sort, paginate, or project a collection: `/posts?author=99&tag=rest&sort=published_at&page=2`.

A path parameter says "give me this exact thing." A query parameter says "give me things from this set that match these criteria."

```mermaid
flowchart TD
    Q{"Does this value identify<br/>one specific resource,<br/>or filter/sort/page a set?"}
    Q -->|"Identifies one thing"| PATH["Path parameter<br/>/posts/42"]
    Q -->|"Filters, sorts, or<br/>paginates a collection"| QUERY["Query parameter<br/>/posts?status=published"]
```
*"Give me this exact thing" is a path; "give me things matching this" is a query string.*

One common mistake: putting filter criteria in the path because "it feels more RESTy." It isn't. `/posts/published` as a collection of published posts looks clean but breaks your collection pattern — is `published` an ID? A filter? A category? Stick to `/posts?status=published`.

Another common mistake: using query parameters to identify a singleton. `/comments?id=7` is ambiguous — does this return a list with one item, or a singleton? Use `/comments/7`.

### Naming conventions

These are broadly adopted across well-designed APIs:

| Convention | Rule | Example |
|---|---|---|
| Plural nouns | Collections always plural | `/posts`, `/users`, `/tags` |
| Lowercase | No uppercase in paths | `/blog-posts`, not `/BlogPosts` |
| Hyphens | Word separators in multi-word segments | `/blog-posts`, not `/blog_posts` |
| No trailing slash | Consistency, no ambiguity | `/posts`, not `/posts/` |
| No file extensions | Content type via headers, not path | `/posts/42`, not `/posts/42.json` |
| No verbs in path | Actions go in HTTP methods | `/posts`, not `/getPosts` |

The hyphen vs. underscore debate is real. Underscores are sometimes misrendered in hyperlinks (rendered as a continuation of underline formatting). Hyphens are safer in paths. Query parameter names often use underscores because query strings are less likely to be hyperlinked — but pick one and be consistent.

### Don't leak your database schema

The most insidious URI mistake is designing paths that mirror your database tables. If your tables are `blog_post`, `blog_post_tag`, and `blog_post_comment`, you might be tempted to produce:

```
/blog_post
/blog_post_tag
/blog_post_comment
```

This is wrong in three ways: it uses underscores instead of hyphens, it uses singular instead of plural, and most importantly, it exposes your internal data model. If you rename or restructure the table, the URI changes — and URIs should be stable. Design URIs around domain concepts, not storage concepts.

---

## The workflow (copy this)

Follow these steps every time you design a URI surface.

**1. List your domain nouns.**
Write down every "thing" your API deals with. For a blog: Post, Comment, Author, Tag.

**2. Classify each noun.**
For each noun, decide: is it a first-class resource (can stand alone, has its own lifecycle), or is it subordinate (only meaningful attached to a parent)?

**3. Choose collection names.**
Pluralize, lowercase, hyphenate. `Post` → `/posts`. `BlogAuthor` → `/blog-authors` (or just `/authors` if the domain is only blogs).

**4. Add singleton paths.**
For each collection, add the item path using `{id}` or `{slug}` as the identifier placeholder.

**5. Decide nesting for each relationship.**
For every relationship between nouns, ask: "Does the child exist without the parent?" If no — nest. If yes — reference (query param or top-level collection).

**6. Add query parameters for list behavior.**
For each collection endpoint, decide which filters, sorts, and pagination parameters it accepts. Write them out explicitly.

**7. Check your work.**
- Does any path segment contain a verb? Remove it.
- Does any path go deeper than three levels? Consider flattening.
- Could a new engineer guess any path from the others? If not, find the inconsistency.

**8. Document the map.**
Lay every path on one page in a table: method, path, description. This is your resource map and the deliverable for this lesson.

---

## Produce the artifact

Below is a complete resource map for a blog API. Fill this pattern in for your own domain. The justification column is the design work — force yourself to write it.

### Blog API — Resource Map

#### Authors

| Method | Path | Description |
|---|---|---|
| `GET` | `/authors` | List all authors |
| `POST` | `/authors` | Create an author |
| `GET` | `/authors/{id}` | Fetch one author |
| `PATCH` | `/authors/{id}` | Update an author |
| `DELETE` | `/authors/{id}` | Delete an author |

**Nesting decision:** Authors are top-level. A post references an author, but authors exist independently — an author can exist before writing any posts.

---

#### Posts

| Method | Path | Description |
|---|---|---|
| `GET` | `/posts` | List posts; supports `?author_id=`, `?tag=`, `?status=`, `?sort=`, `?page=`, `?per_page=` |
| `POST` | `/posts` | Create a post |
| `GET` | `/posts/{id}` | Fetch one post |
| `PATCH` | `/posts/{id}` | Update a post (partial) |
| `DELETE` | `/posts/{id}` | Delete a post |

**Nesting decision:** Posts are top-level. They belong to an author, but the author relationship is a filter (`?author_id=99`), not a hierarchical address. A post's identity does not require knowing its author's ID.

---

#### Comments

| Method | Path | Description |
|---|---|---|
| `GET` | `/posts/{post_id}/comments` | List comments on a post |
| `POST` | `/posts/{post_id}/comments` | Add a comment to a post |
| `GET` | `/posts/{post_id}/comments/{id}` | Fetch one comment |
| `PATCH` | `/posts/{post_id}/comments/{id}` | Edit a comment |
| `DELETE` | `/posts/{post_id}/comments/{id}` | Delete a comment |

**Nesting decision:** Comments are nested under posts. A comment has no meaning without its post — you would never browse "all comments globally" as a first-class operation, and a comment's lifecycle is entirely owned by its post. One level of nesting is acceptable here; two is the practical limit.

---

#### Tags

| Method | Path | Description |
|---|---|---|
| `GET` | `/tags` | List all tags |
| `POST` | `/tags` | Create a tag |
| `GET` | `/tags/{slug}` | Fetch one tag (by slug) |
| `DELETE` | `/tags/{slug}` | Delete a tag |

**Nesting decision:** Tags are top-level. They are shared across posts — many posts can carry the same tag, so a tag is not owned by any single post. The relationship between posts and tags is a many-to-many; neither owns the other.

**Slug choice:** Tags use slugs (`rest-api`, `web-development`) rather than numeric IDs because tag identities are inherently human-readable, and clients typically want to construct tag URLs from the tag name without an extra lookup.

---

#### Post-Tag relationship

| Method | Path | Description |
|---|---|---|
| `PUT` | `/posts/{post_id}/tags/{slug}` | Add a tag to a post |
| `DELETE` | `/posts/{post_id}/tags/{slug}` | Remove a tag from a post |
| `GET` | `/posts/{post_id}/tags` | List tags on a post |

**Design note:** The relationship itself (post has tag) is a sub-resource of the post. `PUT` here is idempotent — applying the same tag twice is a no-op. This is a common pattern for many-to-many association management without a dedicated join-resource endpoint.

---

#### Query parameter catalog

Collect your query parameters here so they are consistent across all list endpoints.

| Parameter | Type | Applies to | Meaning |
|---|---|---|---|
| `author_id` | integer | `GET /posts` | Filter by author |
| `tag` | string | `GET /posts` | Filter by tag slug; may repeat for AND/OR |
| `status` | enum: `draft`, `published` | `GET /posts` | Filter by publication status |
| `sort` | string | `GET /posts` | Field to sort by; prefix `-` for descending |
| `page` | integer | all collections | Page number (1-indexed) |
| `per_page` | integer | all collections | Items per page; capped by server |
| `q` | string | `GET /posts`, `GET /authors` | Full-text search |

---

## Pitfalls

### 1. Nesting too deep

**Mistake:** `/posts/{post_id}/comments/{comment_id}/replies/{reply_id}/likes/{like_id}`

**Why it hurts:** Every level of nesting forces the client to know the full ancestor chain to address any resource. The path becomes brittle — if comments move to a different context, all paths break.

**Fix:** Ask whether the deeply-nested resource needs to be addressed independently. If so, give it a top-level path and use query parameters for context: `/likes?comment_id={comment_id}`. A rule of thumb: stop nesting at two levels.

```mermaid
flowchart LR
    subgraph Mistake["Mistake: five levels deep"]
        direction LR
        P1["posts/{id}"] --> C1["comments/{id}"] --> R1["replies/{id}"] --> L1["likes/{id}"]
    end
    subgraph Fix["Fix: flatten, keep context as a filter"]
        direction LR
        L2["/likes/{id}"]
        Q2["?comment_id={id}"]
        L2 -.-> Q2
    end
```
*Every extra level forces the client to know the whole ancestor chain just to build a URL.*

---

### 2. Verbs in the path

**Mistake:** `POST /posts/42/publish`, `GET /posts/search`, `POST /users/login`

**Why it hurts:** You are re-inventing HTTP methods. `POST /posts/42/publish` is a custom action that HTTP has no way to describe semantically — proxies, caches, and clients can't reason about it.

**Fix:** Model the action as a state change on a resource. `publish` is a state transition: `PATCH /posts/42` with body `{"status": "published"}`. `search` is a filter: `GET /posts?q=rest`. `login` is session creation: `POST /sessions` or `POST /auth/tokens`. If you genuinely have an action that resists resource modeling, prefer `POST` to a noun endpoint over inventing a verb.

---

### 3. Inconsistent pluralization

**Mistake:** `/user`, `/posts`, `/comment`, `/tags` — some plural, some singular, mixed.

**Why it hurts:** The client has to memorize which resources are plural and which are singular. There's no guessing rule.

**Fix:** Always plural for collections, no exceptions. `/users`, `/posts`, `/comments`, `/tags`. Enforce this in a linter or API review checklist.

---

### 4. Leaking the database

**Mistake:** `/tbl_user_accounts/{id}`, `/post_categories/{id}`, `/user_post_tag_xref`

**Why it hurts:** You've coupled your API contract to your storage schema. A future refactor (renaming a table, splitting it, migrating to a different store) becomes a breaking API change.

**Fix:** Name resources after domain concepts, not storage artifacts. The URI surface is a public contract; the storage layer is an implementation detail.

---

### 5. Mutable slugs

**Mistake:** Using the post title as a slug and allowing titles to change: `/posts/my-post-title`, then the user renames the post and it becomes `/posts/a-different-title`.

**Why it hurts:** Every external link to the old slug breaks. Search engine indexing is lost. Bookmarks fail.

**Fix:** Either use immutable IDs (numeric or UUID), or use slugs that are set once at creation and never change. If you must allow slug changes, issue a `301 Moved Permanently` redirect from old slug to new.

---

### 6. Filtering via path instead of query

**Mistake:** `/posts/published`, `/posts/draft`, `/posts/featured` — treating filter states as path segments.

**Why it hurts:** `published` looks like an ID. You've invented a parallel naming space that conflicts with numeric IDs. What if a post ID is `published`? What if you add more states?

**Fix:** Filter via query parameters: `/posts?status=published`, `/posts?status=draft`, `/posts?featured=true`. Path segments identify resources; query parameters filter them.

---

### 7. No consistency across teams

**Mistake:** One team uses `/user-profiles`, another uses `/userProfiles`, another uses `/user_profiles`.

**Why it hurts:** Clients integrating multiple endpoints have to handle three different naming styles. Onboarding is slower and error-prone.

**Fix:** Document naming conventions in a shared API style guide before any endpoints ship. Enforce them with linting (covered in L10). Make the first endpoint you write the template for all others.

---

## Terms used

**Resource** — A named concept in your domain that can be addressed via a URI. Resources are nouns: posts, users, comments, tags. Not verbs, not actions.

**Collection** — The set of all instances of a resource type. Addressed as a plural noun: `/posts`. Responds to `GET` (list) and `POST` (create).

**Singleton** — One specific instance of a resource. Addressed by appending an identifier: `/posts/42`. Responds to `GET`, `PUT`, `PATCH`, `DELETE`.

**Nesting** — Expressing a parent-child relationship by placing the child's path segment under the parent's: `/posts/42/comments`.

**Sub-resource** — A resource whose address is nested under another resource. Comments are a sub-resource of posts in `/posts/{id}/comments`.

**Path parameter** — A variable segment in a URI path that identifies a specific resource: the `42` in `/posts/42`. Written as `{id}` or `:id` in route templates.

**Query parameter** — A key-value pair in the query string used to filter, sort, or paginate: `/posts?status=published&sort=-published_at`.

**Slug** — A human-readable, URL-safe string used as an identifier, typically derived from a name: `how-to-design-rest-apis` instead of `42`.

**UUID** — Universally Unique Identifier. A 128-bit random identifier, commonly used when you want opaque, non-sequential IDs that don't reveal record counts or creation order.

**Resource map** — A complete table of every URI in an API surface: method, path, description. The deliverable of this lesson and the starting artifact for API design.

**Many-to-many** — A relationship where each instance of A can relate to multiple instances of B and vice versa. Posts and tags are many-to-many. Managed via a join sub-resource or query parameter.

---

## Going deeper

The next natural question after "what path?" is "what method, and what does the response look like?" That is L03: **HTTP Methods and Status Codes: Honoring the Contract** — which formalizes the semantics of `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, and the idempotency guarantees clients and caches rely on. Once your URI map is solid, the method layer is where you specify what each address actually *does*.

Before moving on, study one real API's URI design:

- **GitHub REST API** (`api.github.com`) — well-documented, consistent plural nouns, clean nesting (`/repos/{owner}/{repo}/issues/{issue_number}/comments`). Note how they stop at two or three levels even for deeply relational resources.
- **Stripe API** (`stripe.com/docs/api`) — financial domain, strong consistency, useful examples of when to flatten vs nest (charges are top-level even though they relate to customers).
- **Twilio** — look at how they handle sub-resources for things like calls and recordings.

For each: draw the resource map. Name every collection and item path. Mark every nested relationship and ask yourself whether you agree with the nesting decision.

The test for this rung: given a new domain (an e-commerce store: products, orders, line items, customers, reviews), produce a complete resource map without looking anything up. If you can do that with confidence, you are ready for L03.
