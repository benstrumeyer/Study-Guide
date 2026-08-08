# Lesson 3 — GraphQL Schema and Type System

> **Your schema is a promise, not a suggestion**: the SDL you write is the contract the server enforces and the map every client navigates by.

**Tier:** Novice  ·  **Lesson handle:** Write the SDL schema for a small domain (users, posts, comments, tags) with at least one enum, one interface or union, one input type, and deliberate nullability on every field; comment three fields explaining each nullability choice.

---

## Intuition

Imagine you are the lead architect on a large commercial building. Before a single beam goes up, you produce a full set of blueprints: every room is named and dimensioned, every door is drawn with its swing direction, every corridor shows where it leads and where it dead-ends. The blueprints are not suggestions — they are the law of the building. A contractor who tries to add a hallway between two rooms that aren't adjacent in the plans will fail inspection. A guest who asks to walk through a wall that isn't a door simply cannot do it.

The GraphQL Schema Definition Language (SDL) is exactly those blueprints. Every type is a room. Every field is a door. Every connection between types is a corridor that the architect drew on purpose. When a client sends a query, it is a guest walking a route through the building: "Start in the lobby (Query), go to Room User, open the door marked `posts`, walk into Post, open the door marked `author`, come back to User." The server — playing inspector — checks the route against the blueprints at every step. If a door doesn't appear in the schema, the guest cannot open it, regardless of whether the data is sitting right behind the wall.

This architectural framing carries one important corollary: the schema describes the *domain*, not the database. A well-designed building doesn't look like the supply closets and loading docks that contractors used during construction; it looks like the spaces guests actually inhabit. The same discipline applies here. Your schema should reflect the shape of your problem domain — users, posts, the relationships between them — not the shape of your PostgreSQL tables or your REST endpoints. That distinction will feel abstract until you've been burned by it. Trust it.

---

## What's actually happening

### SDL basics — types, fields, and the root types

The Schema Definition Language is a text format for declaring the shape of a GraphQL API. Everything in SDL is declarative: you describe *what exists*, not *how to fetch it*. The execution machinery (resolvers, databases) comes later.

A minimal type looks like this:

```graphql
type Post {
  id: ID!
  title: String!
  body: String
}
```

`type` is the keyword. `Post` is the name. Inside the braces are fields: each has a name, a colon, and a type annotation. The `!` suffix means non-null (we'll come back to this at length). This is the whole SDL grammar for object types — there is very little syntactic ceremony.

Every GraphQL schema has at most three special **root types**: `Query`, `Mutation`, and `Subscription`. These are the entry points for every operation a client can make. Think of them as the front doors of the building — all traversal starts here.

```graphql
type Query {
  post(id: ID!): Post
  posts: [Post!]!
}

type Mutation {
  createPost(input: CreatePostInput!): Post!
}
```

`Query` fields are read operations. `Mutation` fields are write operations with side effects. `Subscription` fields open a long-lived channel and push data when events happen. There is no architectural difference between these three and any other object type; they are just designated entry points by convention.

One subtlety worth naming: the root types are the *only* entry points. There is no way to start a traversal from `Post` directly unless `Query` exposes a door to `Post`. This is what makes the schema a controlled graph rather than an open database — clients walk the graph from roots you define.

### Scalars

Scalars are the leaf nodes of the graph — fields that resolve to a concrete value rather than another object. GraphQL ships with five built-in scalars:

- **Int** — a 32-bit signed integer.
- **Float** — a double-precision floating-point number.
- **String** — a UTF-8 string.
- **Boolean** — true or false.
- **ID** — a serialized string that represents a unique identifier. Critically, `ID` is *opaque* — clients must treat it as an uninterpreted string, never assuming it is numeric or guessable. This lets backends swap from integer primary keys to UUIDs to base64-encoded cursors without breaking the contract.

You can also define **custom scalars** for domain-specific leaf types:

```graphql
scalar DateTime
scalar URL
scalar EmailAddress
```

Declaring a custom scalar in SDL says "this field returns a value of this kind," but it does not define serialization or validation. That work lives in your server's scalar implementation, where you write code to serialize to JSON, deserialize from client input, and validate incoming values. Common libraries ship ready-made implementations for `DateTime`, `JSON`, `UUID`, and others; you rarely need to implement the low-level logic yourself. What matters in SDL design is that you choose `DateTime` over a raw `String` whenever the semantic is date-like — it communicates intent, enables tooling, and makes your schema self-documenting.

### Enums

An enum is a scalar with a closed set of named values. If a field can only ever hold one of a fixed list of states, use an enum rather than a string. This choice moves contract enforcement from documentation into the schema itself — the server rejects any value outside the enum at parse time, before your resolver ever runs.

```graphql
enum PostStatus {
  DRAFT
  PUBLISHED
  ARCHIVED
}

type Post {
  status: PostStatus!
}
```

Enum values are conventionally all-caps in GraphQL (mirroring how many languages represent constants). Clients sending a mutation must pass one of these exact values. Adding a new value (`SCHEDULED`, say) is a non-breaking change because existing clients that don't know about it simply won't send or display it. Removing a value is breaking.

### Input types vs object types

Here is a distinction that trips up nearly every developer new to GraphQL: **you cannot use an object type as a mutation argument**. The two are semantically separate even when they look identical.

An object type describes *output* — data the server sends to the client. An input type describes *input* — structured arguments the client sends to the server. SDL uses the `input` keyword to mark the difference:

```graphql
# Object type — output shape
type Post {
  id: ID!
  title: String!
  author: User!
}

# Input type — argument shape for creating a post
input CreatePostInput {
  title: String!
  body: String
  tagIds: [ID!]
  status: PostStatus
}
```

Why the separation? Several reasons. Output types can have computed fields backed by resolvers; input types cannot — every field must be a literal value the client provides. Output types can form cycles (Post → User → posts → Post); input type cycles are forbidden. Output types support interfaces and unions; input types do not. And from a design perspective, what you want to *create* is almost never identical to what you want to *read back* — the input shape typically omits `id` (server-generated), computed fields, and nested objects you'd express as IDs rather than full types.

The practical rule: every mutation argument that is more than a single scalar should be an input type. This also keeps your root mutation signatures clean — a single `input:` argument is far easier to extend than a sprawling list of positional scalar arguments.

### Interfaces and unions

When multiple types share a guaranteed set of fields, an **interface** names that contract:

```graphql
interface Node {
  id: ID!
}

interface Timestamped {
  createdAt: DateTime!
  updatedAt: DateTime!
}

type User implements Node & Timestamped {
  id: ID!
  createdAt: DateTime!
  updatedAt: DateTime!
  email: String!
  displayName: String!
}

type Post implements Node & Timestamped {
  id: ID!
  createdAt: DateTime!
  updatedAt: DateTime!
  title: String!
  status: PostStatus!
}
```

A type that `implements` an interface must include all of the interface's fields (the server enforces this at schema build time). Clients can query against the interface and get back any implementing type, using inline fragments (`... on Post { title }`) to access type-specific fields.

The `Node` interface is a widely-adopted convention in the GraphQL ecosystem. By giving every object a globally unique `id: ID!`, you enable a `node(id: ID!): Node` root query that fetches any object by ID regardless of type — a powerful capability for caches and clients that need to refetch individual objects.

A **union** is looser: it says "this field returns one of these types" without requiring any shared fields:

```graphql
union SearchResult = User | Post | Comment | Tag
```

A query against a union *must* use inline fragments to access fields, because there is no guaranteed common structure:

```graphql
query {
  search(term: "graphql") {
    ... on Post { id title }
    ... on User { id displayName }
    ... on Comment { id body }
  }
}
```

Choose an interface when the types genuinely share fields and those fields are meaningful to query against abstractly. Choose a union when the types are truly heterogeneous — grouped only by their role as possible return values, not by shared structure. A search result is a classic union case; a "content item" that always has `id`, `createdAt`, and `author` is an interface case.

```mermaid
classDiagram
    class Node {
        <<interface>>
        +ID id
    }
    class Authored {
        <<interface>>
        +ID id
        +User author
        +DateTime createdAt
        +DateTime updatedAt
    }
    class User {
        +ID id
        +String email
        +Post[] posts
    }
    class Post {
        +ID id
        +PostStatus status
        +Tag[] tags
    }
    class Comment {
        +ID id
        +Post post
        +Comment parent
    }
    class Tag {
        +ID id
        +String name
    }
    Node <|.. User
    Node <|.. Post
    Node <|.. Comment
    Node <|.. Tag
    Authored <|.. Post
    Authored <|.. Comment
    User "1" --> "*" Post : posts
    Post "1" --> "*" Tag : tags
    Comment --> Post : post
    Comment --> Comment : parent
```
*The two interfaces (`Node`, `Authored`) and the concrete types that implement them from the domain schema below — the same "blueprint" the SDL declares, drawn as a graph.*

### Nullability as a contract

This is the most consequential design decision in your schema, and it deserves the most care.

In GraphQL's type system, every field is *nullable by default*. `body: String` means "this field may return a string or null." `body: String!` — the exclamation mark — means "this field will always return a string; null is not a valid value." This is the opposite default from most typed languages, where values are non-null unless explicitly marked optional.

Why does this matter so much? Because of what happens when a non-null field actually resolves to null at runtime. GraphQL's execution engine has a rule: when a non-null field returns null, the error propagates *upward* to the nearest nullable parent, which is then nulled out. If the nearest nullable parent is the root query field, the entire query's data payload becomes null. The error still appears in the `errors` array, but the client sees a null data object where it expected a full response.

This propagation behavior is called **null propagation** and it is deliberately aggressive. The designers' reasoning was: if you promised something non-null and it came back null, *something went wrong*, and returning a partial response with a missing required field would be worse than returning nothing for that subtree. Better to surface the failure loudly than silently deliver corrupted data.

The practical implication: **non-null is a promise with teeth**. When you mark a field `!`, you are committing that every resolver for that field will always return a value — no exceptions, no edge cases, no future database columns that might be null. If you are not confident about that, leave the field nullable.

A useful heuristic for each field:

- **Non-null (`!`)** when: the field is a stable identifier (`id`), a system-generated timestamp, a field the server computes deterministically, or a relationship that is enforced as required at the data model level.
- **Nullable** when: the field might not be populated yet (a profile bio), the relationship is optional (a post might have no featured image), the data comes from an external system that might fail, or you are unsure and want a safe default.

The most dangerous anti-pattern is marking everything non-null because it looks cleaner. A single resolver that legitimately returns null in an edge case will propagate upward and wipe out a response subtree you didn't expect. The second most dangerous pattern is marking everything nullable: you force every client to defensively handle null on fields they know will never be null in practice, cluttering their code with unnecessary checks.

One more nullability concept: the **`@deprecated` directive** is your escape valve for fields you want to phase out without removing:

```graphql
type User {
  username: String @deprecated(reason: "Use displayName instead")
  displayName: String!
}
```

Deprecated fields still function; they just signal to clients (and to introspection tooling) that the field is on its way out.

### List types and the double-bang

Lists introduce two nullability positions: the list itself, and the elements inside it.

```graphql
posts: [Post]      # nullable list of nullable Posts
posts: [Post!]     # nullable list of non-null Posts
posts: [Post]!     # non-null list of nullable Posts
posts: [Post!]!    # non-null list of non-null Posts
```

The `[Post!]!` form is the most common choice for collections that clearly exist and clearly contain only valid objects. Read it as: "this will always return a list (never null), and every item in that list will be a Post (no null slots in the array)."

When would you use a nullable list? When the collection genuinely might not exist — for example, a user's `profileLinks: [URL]` where a new user has none at all versus an empty array. In most cases, returning an empty array is preferable to returning null for a list — it is easier for clients to handle and clearer in intent. Reserve the nullable list for truly optional collections.

The double-bang `[Post!]!` is so common that it has become almost a default for root query fields and relationships. You will see it and write it constantly.

### Arguments parameterize fields

A single GraphQL field can serve many different client needs through **arguments**. Arguments let one field act as a filter, a sorter, a paginator, and a configuration point all at once.

```graphql
type Query {
  posts(
    status: PostStatus
    authorId: ID
    orderBy: PostOrderByInput
    first: Int
    after: String
  ): [Post!]!
}
```

This single `posts` field replaces what in REST might be half a dozen endpoints or a complicated query-string convention. Arguments are declared with a name, a type, and an optional default value. They can be scalars, enums, or input types — never object types.

A subtle but important point: arguments are part of the schema contract. Adding an optional argument is non-breaking. Removing an argument or making an optional argument required is breaking. This means argument design deserves the same forward-looking care as field design — you are making commitments that clients will depend on.

### Introspection — the schema is queryable

GraphQL has a remarkable property: the schema is itself queryable through a set of built-in types that begin with double underscores. A client can send a query like:

```graphql
{
  __schema {
    types {
      name
      kind
      fields {
        name
        type { name kind ofType { name kind } }
      }
    }
  }
}
```

and receive a complete description of every type, field, argument, and directive in the schema. This is called **introspection**, and it is what powers every GraphQL development tool: GraphiQL, Apollo Sandbox, Postman, and all code generators use introspection to build their type-aware UIs and client libraries.

Introspection is enabled by default in most server frameworks. In development, this is invaluable. In production, many teams disable introspection (or restrict it to authenticated users) because it gives potential attackers a complete map of your API surface — the same detailed blueprints that make development so productive also make reconnaissance easier. This is a decision worth making consciously rather than leaving at the framework default.

### Graph shape vs REST resource tree

REST organizes data as a tree of resources: `/users/{id}`, `/users/{id}/posts`, `/users/{id}/posts/{postId}/comments`. Each resource is a fixed URL with a fixed shape. Relationships are expressed as URLs you follow.

GraphQL organizes data as a connected graph: the same `User` type is reachable from a direct `user(id: ID!)` root query, from a `Post`'s `author` field, from a `Comment`'s `author` field, from a search result, and from a subscription event. There is no canonical "path" to a User — it is a node in the graph and can be reached from many directions.

This graph shape is not just aesthetic. It has practical consequences:

- **Normalizing clients** (like Apollo Client) can cache `User` objects by ID and automatically update every part of the UI that references that user when a mutation returns an updated user, regardless of which query path fetched it.
- **Depth** becomes a design question. In REST, a deeply nested relationship requires a new endpoint. In GraphQL, it requires only connecting types in the schema — and then you must decide how deep to allow queries to traverse before hitting cost limits (a rung 5 topic).
- **Circular references** are natural and expected. `Post` has an `author: User!` field; `User` has a `posts: [Post!]!` field. This is a cycle. It is fine in output types. Your resolvers handle it gracefully because execution follows the selection set, not the type graph — a client query that traverses `User → posts → author → posts` will compute that, but only because the query explicitly asked for it.

The design discipline that follows from graph thinking: don't mirror your database schema, mirror your domain. If users and authors are the same concept in your domain, they should be one `User` type — not separate `User` and `Author` types just because they live in different REST endpoints or different database tables.

---

## The workflow (copy this)

1. **List domain entities.** Write down every noun in your domain: User, Post, Comment, Tag, Category, Reaction. Don't reach for the keyboard yet. This is a paper exercise.

2. **Draft object types.** For each entity, list its fields with rough types. Don't decide nullability yet. Focus on completeness — what data does each entity carry?

3. **Decide nullability per field, with a reason.** For every field you wrote, ask: "Can this legitimately be absent?" If yes, leave it nullable. If no, mark it `!`. Write a one-line comment on any field where the decision is non-obvious. Three commented fields is the minimum for the lesson artifact.

4. **Identify shapes that repeat or vary.** If multiple types share fields (e.g., every content type has `id`, `createdAt`, `author`), extract an interface. If a field returns several possible types, use a union. If arguments to a mutation require a structured object, write an input type. If a field can hold only a closed set of values, write an enum.

5. **Wire the root types.** Write your `Query`, `Mutation`, and (if needed) `Subscription` types. Every field on these types is an entry point. Ask: "What does a client need to fetch? What can a client change?" One field per use-case is a good starting discipline; you can combine with arguments.

6. **Review for graph connectivity.** Read your schema as a graph traversal. Can you reach every entity that clients need from some root? Are there island types (declared but unreachable from roots)? Are there relationships between types you forgot to express? Can you traverse from `User` to their `posts` and from a `Post` back to its `author`?

---

## Produce the artifact

Below is a fully-annotated SDL schema for a simple publishing domain (users, posts, comments, tags). Study the nullability comments — they are the main deliverable of the lesson. Then produce your own, starting from a domain you know well.

```graphql
# ─────────────────────────────────────────────
# SCALARS
# ─────────────────────────────────────────────
scalar DateTime
scalar URL

# ─────────────────────────────────────────────
# ENUMS
# ─────────────────────────────────────────────
enum PostStatus {
  DRAFT
  PUBLISHED
  ARCHIVED
}

enum CommentStatus {
  VISIBLE
  HIDDEN_BY_AUTHOR
  REMOVED_BY_MODERATOR
}

enum OrderDirection {
  ASC
  DESC
}

# ─────────────────────────────────────────────
# INTERFACES
# ─────────────────────────────────────────────

# Every addressable object gets a globally unique ID.
# This enables a node(id: ID!): Node root query for
# cache-friendly refetching by any client.
interface Node {
  id: ID!
}

# Any content type created by a user and timestamped.
interface Authored {
  id: ID!
  author: User!        # non-null: every piece of content must have an author
  createdAt: DateTime! # non-null: set by server on creation, never absent
  updatedAt: DateTime! # non-null: always reflects last write, even if same as createdAt
}

# ─────────────────────────────────────────────
# OBJECT TYPES
# ─────────────────────────────────────────────

type User implements Node {
  id: ID!
  email: String!
  displayName: String!
  # avatarUrl is nullable: a new user may not have uploaded a photo yet.
  # Marking it non-null would require a placeholder URL in the DB for every user.
  avatarUrl: URL
  bio: String          # nullable: many users never fill this in
  posts: [Post!]!      # non-null list, non-null items: a user always has a posts
                       # collection (empty array if none); no null slots in the list
  createdAt: DateTime!
}

type Post implements Node & Authored {
  id: ID!
  author: User!
  createdAt: DateTime!
  updatedAt: DateTime!
  title: String!
  # slug is nullable: drafted posts may not have a slug yet; the slug
  # is only guaranteed once the post is PUBLISHED.
  slug: String
  body: String!
  status: PostStatus!
  tags: [Tag!]!        # non-null list, non-null items: always returns a list;
                       # an untagged post returns []
  # featuredImage is nullable: many posts have no featured image.
  featuredImage: URL
  comments(
    status: CommentStatus
    first: Int
    after: String
  ): [Comment!]!
  viewCount: Int!      # non-null: server always tracks this, defaults to 0
}

type Comment implements Node & Authored {
  id: ID!
  author: User!
  createdAt: DateTime!
  updatedAt: DateTime!
  body: String!
  status: CommentStatus!
  post: Post!          # non-null: a comment always belongs to exactly one post
  # parent is nullable: top-level comments have no parent; nested replies do.
  parent: Comment
  replies: [Comment!]! # non-null list: always a list (empty if no replies)
}

type Tag implements Node {
  id: ID!
  name: String!
  slug: String!
  # description is nullable: many tags are short enough to be self-explanatory.
  description: String
  posts(first: Int, after: String): [Post!]!
}

# ─────────────────────────────────────────────
# UNION — search returns heterogeneous results
# ─────────────────────────────────────────────
union SearchResult = Post | User | Tag

# ─────────────────────────────────────────────
# INPUT TYPES
# ─────────────────────────────────────────────
input CreatePostInput {
  title: String!
  body: String!
  status: PostStatus!
  tagIds: [ID!]        # nullable: author may not tag on creation
  featuredImage: URL
}

input UpdatePostInput {
  title: String
  body: String
  status: PostStatus
  tagIds: [ID!]
  featuredImage: URL
}

input CreateCommentInput {
  postId: ID!
  body: String!
  parentId: ID         # nullable: only provided for nested replies
}

input PostOrderByInput {
  field: PostOrderField!
  direction: OrderDirection!
}

enum PostOrderField {
  CREATED_AT
  UPDATED_AT
  VIEW_COUNT
  TITLE
}

# ─────────────────────────────────────────────
# ROOT TYPES
# ─────────────────────────────────────────────
type Query {
  node(id: ID!): Node          # nullable: ID might not resolve to any object
  user(id: ID!): User          # nullable: user might not exist
  me: User                     # nullable: caller might be unauthenticated
  post(id: ID!): Post          # nullable: post might not exist
  postBySlug(slug: String!): Post  # nullable: slug might not resolve
  posts(
    status: PostStatus
    authorId: ID
    tagSlug: String
    orderBy: PostOrderByInput
    first: Int
    after: String
  ): [Post!]!
  tags: [Tag!]!
  search(term: String!): [SearchResult!]!
}

type Mutation {
  createPost(input: CreatePostInput!): Post!    # non-null: creation succeeds or errors
  updatePost(id: ID!, input: UpdatePostInput!): Post!
  deletePost(id: ID!): Boolean!
  createComment(input: CreateCommentInput!): Comment!
  deleteComment(id: ID!): Boolean!
}

type Subscription {
  commentAdded(postId: ID!): Comment!
}
```

**Checklist before you submit your artifact:**

- [ ] Every field has a deliberate nullability choice (no "I just did whatever")
- [ ] At least three fields have inline comments explaining the nullability choice
- [ ] At least one enum is present
- [ ] At least one interface or union is present
- [ ] At least one input type is present (separate from any object type)
- [ ] No object type is used as a mutation argument
- [ ] Root types (`Query`, `Mutation`) are present and connect to domain types
- [ ] Every declared type is reachable from at least one root field
- [ ] ID fields use the `ID` scalar, not `Int` or `String`
- [ ] Custom scalars are declared (even if implementation lives elsewhere)

---

## Pitfalls

**Pitfall 1: Making everything non-null**

This is the most tempting mistake, especially for developers coming from languages where nullable is the exception. SDL with `!` everywhere looks crisp and confident. But confidence must be earned. Every non-null field is a promise: "my resolver will always return a value here, without exception, forever." The moment one field in a deeply nested chain legitimately resolves null — a user's bio, a post's featured image, an external service call that failed — null propagation climbs the chain and can wipe out a large portion of the response. The tell: your clients are seeing `data: null` responses with errors on fields you thought were "obviously always there." Fix: audit every `!` and ask what happens when the data source returns null for that field. If you can construct a valid scenario, remove the bang.

**Pitfall 2: Making everything nullable**

The opposite error is equally harmful. Nullable-everything schemas force clients to defend against null on every field access, including ones that are structurally guaranteed: `post.id`, `user.createdAt`, `comment.author`. This produces defensive client code full of optional chaining and null checks on fields that simply cannot be absent. It also means the schema communicates nothing about which fields are truly optional versus which are always present — the schema stops being documentation. The tell: client code is littered with `post?.id` and `comment?.author?.displayName` for fields the team knows are never null. Fix: mark genuinely required fields non-null, and treat nullable as a semantic signal meaning "this can legitimately be absent."

**Pitfall 3: Reusing object types as input types**

It is tempting to write a mutation like `createPost(post: Post!): Post!` and reuse the existing `Post` output type as the argument shape. GraphQL will reject this — the spec forbids using output types as input argument types. But beyond the spec violation, it is almost always the wrong model anyway: the `Post` output type includes `id` (server-generated, the client doesn't provide it), `author` (derived from auth context), `viewCount` (server-maintained), and `createdAt` (server-generated). None of these belong in creation input. The tell: your schema file errors with "Expected input type" validation errors. Fix: write a dedicated `CreatePostInput` input type containing only the fields the client actually provides.

**Pitfall 4: Modeling the database 1:1 instead of the domain graph**

This manifests as schemas that look like normalized relational tables: a `PostTag` join-table type with `postId` and `tagId` fields; a `UserPost` type; foreign-key IDs everywhere instead of resolved relationships. Clients are left doing their own joins in application code, which defeats the purpose of GraphQL. The tell: clients are doing `postTag { postId tagId }` and then making separate queries to fetch the `Post` and `Tag` by those IDs. Fix: model the relationships directly. `Post` has `tags: [Tag!]!` and `Tag` has `posts: [Post!]!`. The join table is an implementation detail of your resolver, invisible to the schema.

**Pitfall 5: Forgetting the ID scalar's opacity**

It is common to see schemas where `id` fields are typed as `Int` or `String` rather than `ID`. This seems harmless — `ID` serializes as a string anyway. But the semantic matters. `Int` signals "this is a number you can do arithmetic on." `String` signals "this is text you can parse." `ID` signals "this is an opaque identifier; do not interpret its content." When you type IDs as `Int`, clients start depending on numeric ordering, comparing IDs arithmetically, or constructing IDs from patterns — all behaviors that break if your backend ever moves to UUIDs, hashed IDs, or composite keys. The tell: client code is doing `if (post.id > 100)` or constructing IDs by string interpolation. Fix: use `ID` for every primary key and every foreign-key reference, uniformly.

**Pitfall 6: Leaving introspection unconsidered in production**

Most server frameworks enable introspection by default and many teams ship to production without revisiting this default. Introspection returns a complete machine-readable description of your entire API: every type, every field, every argument. This is extremely useful for developers and attackers equally. The tell: running a production introspection query returns a full schema document to unauthenticated callers. Fix: make a deliberate decision. For internal APIs or authenticated-only APIs, restricting introspection to authenticated users may suffice. For fully public APIs, disabling introspection or using an allow-list of approved queries removes the reconnaissance surface. Either way, the decision should be intentional.

---

## Terms used

- **SDL (Schema Definition Language)**: The text-based syntax used to declare a GraphQL schema — types, fields, directives, and their relationships. It is human-readable and serves as the canonical API contract.

- **Object type**: A named collection of fields in SDL, representing a domain entity (e.g., `User`, `Post`). Object types are used for output — data the server returns to clients.

- **Scalar**: A leaf node in the type system that resolves to a primitive value. Built-in scalars: `Int`, `Float`, `String`, `Boolean`, `ID`. Custom scalars extend these for domain-specific types like `DateTime` or `URL`.

- **Custom scalar**: A developer-defined scalar type declared in SDL and backed by serialization/validation logic in the server. Communicates semantic intent beyond raw primitives.

- **Enum**: A scalar with a fixed, named set of valid values. Declared with the `enum` keyword. The server rejects any value outside the declared set at parse time.

- **Input type**: A structured argument type declared with the `input` keyword. Used only for mutation and query arguments — never for output. Cannot contain output-only fields like resolvers or cyclic references.

- **Interface (GraphQL)**: A named set of fields that multiple object types can implement. A type claiming to implement an interface must include all of the interface's fields. Enables polymorphic queries against a shared field set.

- **Union (GraphQL)**: A type that represents one of several possible object types, with no required shared fields. Queries against a union must use inline fragments to access type-specific fields.

- **Root type**: One of `Query`, `Mutation`, or `Subscription` — the special object types that serve as entry points for all GraphQL operations. All client traversals start from a field on a root type.

- **Nullability**: Whether a field can return null. In SDL, the default is nullable. The `!` suffix marks a field as non-null, which is a contract: null at runtime triggers error propagation upward.

- **Non-null**: A field marked with `!`, asserting it will never return null. If it does at runtime, GraphQL propagates null upward to the nearest nullable parent.

- **List type**: A field that returns an array, written `[Type]`. Combined with nullability markers, the four forms are `[T]`, `[T!]`, `[T]!`, and `[T!]!`, each with distinct semantics for the list's existence and its elements' presence.

- **Argument**: A named, typed parameter on a field. Arguments allow a single field to be parameterized for filtering, sorting, pagination, or configuration. Declared inline with the field definition.

- **Introspection**: GraphQL's built-in capability to query the schema itself via `__schema` and `__type` fields. Powers development tooling and code generators. Can be disabled in production for security reasons.

- **Field (GraphQL)**: A named property on an object type or root type. Every field has a type annotation (scalar, object, enum, interface, or union) and optional arguments.

- **Schema**: The complete description of a GraphQL API's type system — all types, fields, arguments, directives, and their relationships. Defined in SDL and enforced at runtime by the server.

---

## Going deeper

**Read:**
- The GraphQL specification's type system section (graphql.github.io/graphql-spec) covers the formal semantics of every construct introduced in this lesson — especially the null propagation rules, which are worth reading precisely.
- The "Nullability" section of the GraphQL Best Practices guide on graphql.org addresses the tension between non-null and error handling in production schemas.
- Marc-André Giroux's *Production Ready GraphQL* (productionreadygraphql.com) has a full chapter on schema design philosophy, including the graph-vs-resource-tree distinction.

**Practice:**
- Take a small REST API you have used (GitHub, a weather service, anything with a few resources) and draw its resources as a resource tree. Then redesign it as a GraphQL schema in SDL. Notice where the shapes diverge, especially around relationships and shared types.
- Add a custom scalar (`DateTime`, `URL`, or `EmailAddress`) to a schema and implement the serialize/parse/parseLiteral functions in whichever server framework you are using. This forces you to internalize what "custom scalar" means beyond the SDL keyword.
- Deliberately mark a field non-null, have its resolver return null, and observe the propagation in your server's response. Understanding this behavior in a controlled experiment is more lasting than reading about it.

**Bridge to Rung 4:**
The schema you just wrote is a set of blueprints. Every field on every type is a door. Rung 4 asks: what is behind each door? The answer is a **resolver** — a function the server calls to produce the value for a field. In rung 4 you will learn how resolvers compose into a tree that mirrors the selection set, how the server walks that tree field-by-field, and why a naive resolver implementation for the `posts` and `comments` fields in this schema will fire one database query per user in a list — the N+1 problem. The schema you designed here is the input to that lesson; keep it close.
