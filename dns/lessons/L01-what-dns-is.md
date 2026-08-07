# What DNS Is
> DNS maps human-friendly names to machine addresses through a global, hierarchical, massively copied phone book — and understanding the shape of that book explains almost everything DNS does well and badly.

**Tier:** 1/10 - The Phone Book | **Lesson handle:** `what-dns-is`

## Intuition

You know your best friend's name. You almost certainly don't know their phone number by heart anymore — your phone remembers it for you. You tap the name, the phone looks up the number, the call connects. If your friend switches carriers and gets a new number, they update it once, your contacts sync, and you keep tapping the same name without ever noticing anything changed.

That's DNS. The Domain Name System is the internet's contact list: you type `wikipedia.org`, and something behind the scenes translates that name into an IP address like `198.35.26.96` — the actual "phone number" your computer dials to open a connection. Names are for humans; addresses are for machines; DNS is the translation layer that lets each side use the format it's good at.

The phone book metaphor from this guide's handle earns its keep on one more detail: like a real phone book, DNS is *copied everywhere and slightly out of date*. There is no single computer that holds "the DNS." There are millions of servers, each responsible for a small slice, each caching copies of other slices, and none of them guaranteed to be perfectly current. That design choice — distribute everything, tolerate staleness — is why DNS scales to the whole planet, and it's also the seed of nearly every DNS headache you'll ever debug. Hold onto that tension; the rest of this guide is largely about managing it.

This lesson covers the *what* and the *why*: why names exist at all, how a domain name is actually structured (spoiler: you've been reading them backwards), what a "fully qualified" name is, and where the whole system came from. The *how* — the actual lookup machinery — is Rung 2's job.

## What's actually happening

### Why names exist at all

Computers on the internet find each other by IP address. IPv4 addresses look like `93.184.215.14`; IPv6 addresses look like `2606:2800:21f:cb07:6820:80da:af6b:8b2c`. Every packet your machine sends is addressed to a number like that. Names appear nowhere in the packets that actually move your data — by the time traffic flows, the name has done its job and left the stage.

So why have names? Three reasons, each load-bearing:

1. **Humans are bad at numbers.** `google.com` is memorable; `142.250.80.46` is not, and the IPv6 equivalent is hopeless. This was the original motivation and it still matters, but it's actually the *least* important reason today.

2. **Indirection: the name is stable, the address isn't.** A service can move to new servers, change hosting providers, or spread itself across twenty machines on four continents — and the name stays the same. The mapping from name to address is a level of indirection, and like every good level of indirection, it lets the two sides change independently. When a company migrates its website to a new datacenter, it updates a DNS record; billions of bookmarks, links, and configurations keep working untouched. Without this indirection, every address change would require notifying everyone who ever wrote the address down.

3. **One name can mean many addresses — and different addresses for different askers.** A busy site doesn't live on one machine. The name `example-big-site.com` might resolve to different addresses depending on where you are in the world, which servers are healthy right now, or how traffic is being balanced. The name is a *service identity*; the addresses behind it are an implementation detail that can shift second to second. This is the foundation of load balancing, failover, and content delivery networks — all of which are, at bottom, tricks played with the name-to-address mapping.

That third point is worth internalizing early: **a DNS name is not a pointer to a machine; it's a pointer to a set of answers that somebody controls.** Whoever controls the answers controls where your traffic goes. That's what makes DNS powerful, what makes it a security-critical system, and what makes it the first thing to check when "the site is down."

### Before DNS: the hosts file

DNS wasn't the first solution. In the ARPANET era (the 1970s and early 80s), the entire network's name-to-address mapping lived in a single text file called `HOSTS.TXT`, maintained at the Stanford Research Institute's Network Information Center. Every site on the network periodically downloaded a fresh copy. The whole internet's phone book was literally one file that everyone photocopied.

This worked while the network had dozens, then hundreds, of hosts. It collapsed for exactly the reasons you'd predict:

- **It didn't scale.** Every new host meant a bigger file, downloaded by everyone, more often.
- **One choke point.** A single organization had to process every name change for the whole network, by hand.
- **Name collisions.** The file was one flat namespace — there could only be one host called `frodo` on the entire network, and universities kept fighting over the good names.
- **Perpetual staleness.** Between downloads, everyone's copy drifted out of date. Sound familiar? DNS didn't eliminate staleness; it *systematized* it (that's Rung 4's story).

Paul Mockapetris designed DNS in 1983, specified in RFCs 882/883 and then refined into **RFC 1034** (concepts) and **RFC 1035** (implementation) in 1987 — the two documents that remain the constitutional core of DNS today. The design solved all three failures with one structural idea: **make the namespace a hierarchy, and delegate authority along it.** No single file, no single maintainer, no flat namespace. Each organization runs its own slice of the phone book and answers only for its slice.

The hosts file never died, by the way. Your machine still has one — `/etc/hosts` on Linux/macOS, `C:\Windows\System32\drivers\etc\hosts` on Windows — and on most systems it's consulted *before* DNS. It's now a local override mechanism: useful for testing a site against a new server before changing real DNS, and a classic source of "why does this resolve differently on my machine?" mysteries. If a name resolves strangely on exactly one machine, the hosts file is one of the first suspects.

### The hierarchy: read it right-to-left

Here's the structural insight most people never get told: **a domain name is written backwards from how the system thinks about it.** The name `www.example.com` is not "www, then example, then com." It's a path through a tree, read right to left:

- Start at the **root** — the unnamed top of the entire tree.
- Descend to **`com`** — a top-level domain (TLD).
- Descend to **`example`** — a domain registered under `com`.
- Descend to **`www`** — a host (or subdomain) under `example.com`.

Each dot is a boundary between levels of the tree. Each **label** (the text between dots) names a child of the level to its right.

```mermaid
graph TD
    ROOT((". (root)")) --> COM["com"]
    ROOT --> ORG["org"]
    ROOT --> NET["net"]
    ROOT --> UK["uk"]
    COM --> EXAMPLE["example.com"]
    COM --> GOOGLE["google.com"]
    ORG --> WIKI["wikipedia.org"]
    UK --> COUK["co.uk"]
    COUK --> BBC["bbc.co.uk"]
    EXAMPLE --> WWW["www.example.com"]
    EXAMPLE --> MAIL["mail.example.com"]
    EXAMPLE --> API["api.example.com"]
```

**The DNS namespace is one global tree rooted at "." — every domain name is just the path from a node back up to the root, written right-to-left with dots as level separators.**

Some vocabulary this tree gives us, all of which recurs constantly in later rungs:

- **Root**: the top of the tree. Its name is the empty string, conventionally written as a lone dot `.`. Everything is under the root.
- **Top-level domain (TLD)**: the first level down. Generic TLDs like `com`, `org`, `net`; country-code TLDs like `uk`, `de`, `jp`; and hundreds of newer ones like `dev` and `io`. Each TLD is operated by a **registry** under policies coordinated by ICANN.
- **Second-level domain**: what you actually register — `example` under `com` gives you `example.com`. Registering it means the `com` registry records you as the party who controls everything below that point in the tree. Note that some countries structure things differently: in the UK, `co.uk` occupies the second level, so what you register (`bbc.co.uk`) sits at the third. The tree doesn't care; it's levels all the way down.
- **Subdomain**: any name under a domain. `www.example.com`, `api.example.com`, and `deep.nested.thing.example.com` are all subdomains of `example.com`. Crucially, once you own `example.com`, you can create any subdomains you like without asking anyone — that's the delegation of authority working. The registry controls who owns `example.com`; the owner controls everything beneath it.
- **Label**: one dot-separated component. Each label can be up to 63 bytes; a full name can be up to 255 bytes. Labels are **case-insensitive** — `WWW.EXAMPLE.COM` and `www.example.com` are the same name.
- **Domain vs. host**: loosely, a "domain" is an interior point of the tree you have authority over, and a "hostname" is a leaf that actually resolves to an address. In practice the terms blur, and the same name can be both (`example.com` can itself have an address *and* have children).

The genius of the hierarchy is that **it makes names globally unique without global coordination.** Two companies can both have a `www` and a `mail` and an `intranet`, because those labels only need to be unique among their siblings — within one parent domain. The registry only has to ensure `example` is unique within `com`. Nobody has to check the whole world. This is exactly how filesystem paths work (`/home/ben/notes.txt` doesn't collide with `/home/alice/notes.txt`), and the analogy is precise: the DNS namespace is a filesystem for names, with the path written in reverse.

The hierarchy also determines *who answers for what* — each level can hand off ("delegate") responsibility for a subtree to someone else's servers. That handoff mechanism is the subject of Rungs 2 and 5; for now, just register the idea that the tree isn't only a naming scheme, it's an **authority map**.

### FQDNs and the invisible trailing dot

A **fully qualified domain name (FQDN)** is a name spelled out all the way to the root: `www.example.com.` — note the trailing dot. That final dot is the root itself. Technically, every complete DNS name ends in it; browsers and humans just leave it off, and software fills it in.

Why does this pedantic dot matter? Because a name *without* a trailing dot is potentially **relative** — the software resolving it may treat it as incomplete and try appending suffixes from a locally configured **search list**. If your machine's search domain is `corp.example.com` and you type `wiki`, the resolver may try `wiki.corp.example.com.` before (or instead of) `wiki.` as a top-level name. That's convenient on corporate networks — short names "just work" — and it's also a rich vein of confusion:

- The same short name can resolve to different things on different networks.
- A typo'd external domain can accidentally match something on your internal search domain.
- In some environments (Kubernetes is the famous one — see Rung 9), the search list turns *every* external lookup into several failed internal guesses first.

The trailing dot is the off switch for all of that: `www.example.com.` says "this name is absolute, do not append anything, resolve exactly this." In zone files (Rung 3) the distinction is sharp and unforgiving — a missing trailing dot in a zone file makes the name relative to the zone, producing classics like `www.example.com.example.com`. You will make this mistake exactly once, memorably.

```mermaid
flowchart TD
    A["Name to resolve"] --> B{"Ends with a dot?"}
    B -- "yes: 'wiki.internal.'" --> C["Absolute name.\nResolve exactly as written."]
    B -- "no" --> D{"Does resolver policy say\nto try the search list?\n(often: name has few dots)"}
    D -- yes --> E["Try name + each search suffix:\nwiki -> wiki.corp.example.com."]
    D -- no --> F["Treat as absolute anyway:\nwiki -> wiki."]
    E --> G{"Any suffix matched?"}
    G -- yes --> H["Resolved via search list —\nanswer depends on the network you're on"]
    G -- no --> F
```

**A trailing dot makes a name absolute; without it, local search-list configuration may quietly rewrite what you asked for — which is why the same short name can mean different things on different networks.**

### What DNS actually stores (a preview, not the lesson)

The phone book doesn't only hold phone numbers. A real phone book had business addresses, fax numbers, ads. Likewise, DNS names don't map only to IP addresses — a name maps to a set of typed **records**: "here's my IPv4 address," "here's my IPv6 address," "send my mail over there," "here's an arbitrary text note for verification." Rung 3 catalogs the whole alphabet. For this rung, the takeaway is just: **DNS is a general-purpose, distributed, hierarchical key-value store where the keys are names and the values are typed records.** The web-browsing use case is only its most famous customer; email routing, service discovery, domain-ownership verification, and certificate issuance policy all live in the same book.

### The properties that fall out of the design

Put the pieces together — hierarchical namespace, delegated authority, copies everywhere — and DNS's famous personality traits stop being mysterious:

| Design choice | What you gain | What you pay |
|---|---|---|
| Hierarchy with delegated authority | No central bottleneck; anyone can run their slice; names are globally unique without global coordination | A broken handoff anywhere on your path breaks your subtree (Rung 5) |
| Aggressive copying/caching at every layer | Planet-scale read volume; most lookups never leave your vicinity; the system survives partial outages | Changes propagate slowly and unevenly; "I updated it but it still shows the old value" is normal (Rung 4) |
| Names as indirection for addresses | Services move freely; load balancing and failover become possible | Whoever controls the name controls the traffic — DNS becomes a prime attack and outage surface (Rungs 7, 10) |
| Tiny, simple query protocol | Fast, cheap lookups in front of every connection | DNS sits in the critical path of *everything*, so its failures look like everything failing (Rung 10) |

**Every celebrated strength of DNS and every notorious weakness are two sides of the same three design choices — you don't get the planet-scale phone book without the staleness and the blast radius.**

> **Common misconception:** "DNS is a big database somewhere that my computer queries." There is no central database. The namespace is a tree of *authority*: the root knows who runs the TLDs, each TLD registry knows who runs the domains under it, and each domain owner runs (or rents) servers that answer for their own slice. When you look up a name, an answer is assembled by walking that chain of authority — or, far more often, served from a nearby cached copy of a previous walk. Nobody holds the whole book; everybody holds fragments and photocopies. This is also why "just restart the DNS" is not a sentence that means anything.

## The workflow (copy this)

You can verify everything in this lesson from your own terminal in five minutes. This is the Rung-1 warm-up for the dig fluency you'll build in Rung 6 — don't worry about the tool's full output yet; we're just touching the tree.

**1. See a name become an address.**

```bash
# macOS/Linux (dig is standard); Windows: use nslookup, or dig via WSL
dig +short wikipedia.org
```

You'll get back one or more IP addresses. That's the whole core transaction of DNS: name in, addresses out.

**2. Prove the name is indirection, not identity.**

```bash
dig +short google.com
# run it again a few minutes later, or from another network / a phone hotspot
```

Large services routinely return different addresses at different times and places. Same name, different numbers — the name is the stable identity; the addresses are whatever the operator wants them to be right now.

**3. Read a name right-to-left, out loud.**

Take `en.wikipedia.org.` and narrate the tree walk: root (`.`) → `org` TLD → `wikipedia` registered under org → `en` created by Wikipedia under their own authority, no permission needed. Do this with any URL you see today — `docs.github.com`, `mail.google.com`, `www.gov.uk`. The habit of parsing names as tree paths pays off for the rest of this guide.

**4. Use the trailing dot.**

```bash
dig +short wikipedia.org.
```

Same answer as without the dot — because `wikipedia.org` contains enough dots that your resolver treated it as absolute anyway. The dot matters for *short* names on networks with search domains configured; file the mechanism away for Rungs 6 and 9.

**5. Find your hosts file — the living fossil.**

```bash
# macOS / Linux
cat /etc/hosts
# Windows (PowerShell)
Get-Content C:\Windows\System32\drivers\etc\hosts
```

You'll see at least a mapping for `localhost`. This file is the direct descendant of `HOSTS.TXT`, checked before DNS on most systems. Remember it exists: it's both a debugging tool (temporarily point a name anywhere) and a debugging suspect (one machine resolving a name weirdly).

## Produce the artifact

Build a one-page **name anatomy card** for a domain you actually care about (a personal domain, your employer's, or `en.wikipedia.org` if neither). In a text file, produce:

1. **The name in full FQDN form** with the trailing dot, e.g. `en.wikipedia.org.`
2. **A right-to-left breakdown table**: one row per label, with columns for the label, its level (root / TLD / registered domain / subdomain), and *who controls that level* (root zone operators; the TLD registry; the domain owner).
3. **The indirection evidence**: run `dig +short` on the name three times across the day (or from two networks) and paste the results. Note whether the addresses varied.
4. **Your hosts file contents**, with one sentence on when you'd deliberately add an entry to it.
5. **One sentence in your own words** answering: "why couldn't this just be a big shared file?"

Ten minutes of work, and it exercises every concept on this rung: hierarchy, authority, FQDN, indirection, and the hosts-file ancestry. Keep the file — Rung 5 will have you extend it with the delegation chain for the same name.

## Pitfalls

- **Reading names left-to-right.** The most significant part of `www.example.com` is `com`, not `www`. Left-to-right reading is why people think `secure-paypal.evil-site.com` has something to do with PayPal. The controlling authority is always on the *right*; everything left of the registered domain is whatever the domain owner wants it to be. This single habit is also a phishing defense.
- **Thinking a name identifies a machine.** A name identifies *whoever currently controls its records*. One name can point at many machines; many names can point at one machine; the mapping can change under you between two lookups. Never build a mental model (or a system) on "this name == that box."
- **Forgetting the hosts file exists.** When one machine resolves a name differently from every other machine, check the hosts file before blaming DNS. Old test entries in hosts files have burned countless hours.
- **Assuming the "second level" is always the registered domain.** `bbc.co.uk` is registered at the third level because the UK registry structures its namespace with `co.uk` as an intermediate. The generalization "registered domain = two labels" fails often enough that browsers maintain an explicit list (the Public Suffix List) to know where registrations actually happen.
- **Treating case or the trailing dot as significant when they aren't — or insignificant when they are.** Names are case-insensitive everywhere. The trailing dot changes nothing for a typical full name typed into dig, but it changes *everything* for short names on search-domain networks and inside zone files. Know which regime you're in.
- **Believing there's a "the DNS server" to fix.** Because authority is delegated and copies are everywhere, DNS problems are *located* somewhere specific: a particular authority's records, a particular cache's staleness, a particular handoff. "DNS is broken" is the start of a diagnosis, never the end of one. The whole debugging discipline of Rung 6 rests on asking *which* copy of the phone book is wrong.

## Terms used

- **DNS (Domain Name System)** — the distributed, hierarchical system mapping names to typed records, most famously IP addresses. Specified in RFC 1034/1035.
- **IP address** — the numeric address (IPv4 like `93.184.215.14`, IPv6 like `2606:2800:...`) that actually routes traffic between machines.
- **Label** — one dot-separated component of a name (`www`, `example`, `com`); max 63 bytes, case-insensitive.
- **Root** — the unnamed top of the DNS tree, written as `.`; every name descends from it.
- **TLD (top-level domain)** — a first-level name under the root (`com`, `org`, `uk`, `dev`), operated by a registry.
- **Registry** — the organization operating a TLD and recording who owns names under it.
- **Registered domain / second-level domain** — the name you register under a TLD (`example.com`), granting you authority over everything beneath it.
- **Subdomain** — any name under a domain, created freely by the domain's owner.
- **FQDN (fully qualified domain name)** — a complete, absolute name down from the root, properly ending in a trailing dot.
- **Search list / search domain** — locally configured suffixes a resolver may append to short names, making them relative rather than absolute.
- **Hosts file** — the local static name→address table (`/etc/hosts`), descendant of the pre-DNS `HOSTS.TXT`, usually consulted before DNS.
- **Indirection** — the design principle of referring to a thing through a stable name rather than its current location, letting the location change freely.
- **Record** — a typed entry attached to a name (address, mail routing, text, ...); the full catalog is Rung 3.
- **ICANN** — the body coordinating global DNS policy, including which TLDs exist and who operates them.

## Going deeper

- **RFC 1034, sections 2–3** — Mockapetris's own explanation of the design goals and the namespace. Section 2.1 ("the history and reasons behind DNS") is short, readable, and explicitly describes the HOSTS.TXT collapse. The canonical answer to "why is DNS shaped like this?"
- **RFC 1035** — the companion implementation spec: wire format, master file syntax. Skim now; you'll return to it at Rungs 3 and 5.
- **Liu & Albitz, *DNS and BIND*, chapters 1–2** — the classic book-length treatment of exactly this rung's material: history, namespace, delegation philosophy. The rest of the book maps loosely onto Rungs 2–8.
- **The Public Suffix List (publicsuffix.org)** — the real-world patch over "where do registrations actually happen in the tree?" Browsing it is a quick education in how irregular the tree's second level really is.
- **Your own resolver config** — peek at `/etc/resolv.conf` (Linux/macOS) or `ipconfig /all` (Windows) to see your search domains and configured resolvers. You'll understand every field by the end of Rung 2.

## Check yourself

1. Give two reasons names exist beyond "humans can't remember numbers," and explain why the indirection reason matters more to modern infrastructure than memorability does.
2. Parse `mail.support.bbc.co.uk.` right-to-left: name each label's level in the tree and who controls it.
3. What specific failure modes killed the HOSTS.TXT approach, and which single structural idea in DNS addressed all of them?
4. Your colleague types `wiki` in a browser at the office and reaches an internal site; at home the same name fails. Using this lesson's concepts only, what's the most likely explanation, and what would typing `wiki.` (with the dot) test?
5. Why is `secure-login.yourbank.com.attacker-site.net` not a name your bank controls, and which reading habit makes that instantly obvious?

<details><summary>Answers</summary>

1. (a) **Indirection**: the name stays stable while addresses change, so services can move, scale, and fail over without breaking every stored reference. (b) **One-to-many / context-dependent mapping**: a single name can resolve to many addresses, or different addresses per asker, enabling load balancing, geo-routing, and failover. Indirection matters more today because modern services change addresses constantly (autoscaling, migrations, CDNs) — memorability is solved by bookmarks and search, but nothing else solves "the backend moved and nobody noticed."
2. Right-to-left: the trailing `.` is the **root**; `uk` is a **country-code TLD** run by the UK registry (Nominet); `co` is an intermediate level the UK registry structures beneath `uk`; `bbc` is the **registered domain** (registered at the third level), controlled by the BBC; `support` and `mail` are **subdomains** the BBC created under its own authority, no external permission required.
3. Failures: it didn't scale (one growing file downloaded by everyone), it had a central administrative choke point, its flat namespace caused name collisions, and copies were perpetually stale. The structural fix: a **hierarchical namespace with delegated authority** — each organization uniquely owns and administers its own subtree, so uniqueness is only needed among siblings and no central party processes changes. (Staleness wasn't eliminated — it was tamed and systematized via caching rules, Rung 4.)
4. The office network configures a **search domain** (say `corp.company.com`), so the short relative name `wiki` is expanded to `wiki.corp.company.com`, which exists only on/for the corporate network. At home there's no such search domain (and no such internal name), so `wiki` fails. Typing `wiki.` forces the name to be treated as **absolute** — if that fails at the office too, it confirms the search list was doing the work.
5. Authority in DNS flows from the **right**. The registered domain in that name is `attacker-site.net` — everything to its left (`secure-login.yourbank.com` as subdomain labels) is text the attacker freely created under their own domain. The habit: always parse names right-to-left and identify the registered domain before trusting anything to its left.

</details>

## TL;DR

- DNS maps human-stable **names** to machine-usable **records** (mostly IP addresses) — the internet's phone book, copied everywhere and slightly out of date by design.
- Names exist for memorability, for **indirection** (addresses change; names don't), and because one name can front many machines — the name is a service identity, not a machine.
- Before DNS: one flat `HOSTS.TXT` file everyone downloaded. It died of scale, central bottleneck, collisions, and staleness; DNS's fix was a **hierarchical namespace with delegated authority** (RFC 1034/1035, 1983–87).
- Read every domain name **right-to-left**: root (`.`) → TLD → registered domain → subdomains. Each dot is a tree level; each level's owner controls everything beneath it.
- Global uniqueness without global coordination: labels only need to be unique among siblings — same trick as filesystem paths.
- An **FQDN** ends in a trailing dot (the root). Without it, short names may get local **search domains** appended — same name, different answers on different networks.
- Your **hosts file** is the pre-DNS fossil, still checked before DNS: a handy override and a classic one-machine-resolves-weirdly suspect.
- There is no central DNS database — only delegated authorities and countless caches. "DNS is broken" always means *some specific copy or handoff* is broken.
- Every DNS strength (scale, resilience, flexibility) and weakness (staleness, blast radius, attack surface) traces to the same three choices: hierarchy, delegation, caching.
