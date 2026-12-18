# ADR 5: Audience levels, connections, and delivery

Decided 2026-12-17.

## Context
Every Journal document (ADR 4) needs an audience (`to`). Journal is deliberately a somewhat closed network, closer to LinkedIn than to the open fediverse, and federation is limited to approved Journal instances (ADR 2 amendment). Facebook imports bring years of posts written for a different audience, and the Facebook export (checked against a 2021 export of 8,646 posts) carries no per-post privacy setting to map from.

## Decision

### Audience levels
| Level | Who sees it |
|---|---|
| Only me | The author |
| Specific people | Listed `uid`s. A name with no `uid` behind it (e.g. an imported tag) grants nothing until linked to a person, and linking asks the author to confirm before that person gains access to old posts |
| Connections | People the author is mutually connected with |
| Community | Members of a community the author belongs to. Joining a community, on any instance, is what grants its Community posts |
| Public | Every user on every allowed Journal instance. Not the open web: no anonymous access, no search engine indexing |

### Connections, not followers
- A connection is mutual: an ActivityStreams `Offer` of a `Relationship`, answered with `Accept`. There are no one-way follows; broadcasting means posting to Public.
- Connections cross servers whenever the two instances allow each other (2.2). Neither person needs to join the other's community.
- A per-community admin policy restricting outside connections is deferred (story 8.2).

### Audience rules
- A post can't be re-shared to a wider audience than its own.
- A reply's audience is the original post's audience.
- A post's audience can be widened or narrowed after posting. Narrowing warns the author that people who already saw the post may have copies.

### Defaults
- New posts use a per-user default audience, initially Only me.
- Imports default to Only me for the whole import. Before the import runs, the user can pick a different audience, optionally with rules by date range or post type.
- The import-time choice and the later bulk audience tool share one audience-assignment object: the import is the bulk tool scoped to the posts in that import. Each assignment is recorded as a batch (and whether it came from an import default), so posts can be found by how their audience was set, and a batch can be undone.

### Delivery
- **Text and metadata are pushed**, as standard ActivityPub: one delivery per remote instance via its shared inbox, which stores a copy for its local recipients.
- **Narrowing** sends `Update` (new `to`) to instances that still have recipients, and `Delete` to instances that have none left.
- **Media is pulled on view.** Delivered documents carry only media URLs. The viewer's home instance fetches the file from the author's instance with a signed request naming the viewer, and relays it; the author's instance checks the audience on every fetch. A small cache on the viewer's instance honors `Update`/`Delete`.

## Why
Mutual connections make consent the default: nobody can watch a member's posts without the member agreeing, and nothing about a community leaks to outsiders through one-way follows. Restricting connections to fellow community members was rejected because joining a community to reach one person would expose every member's Community posts. Push delivery is what ActivityPub and its libraries are built around, and Journal-only peers honor `Update`/`Delete`; the traffic cost is small because posts are mostly text. Pulling media keeps heavy bytes off the wire until someone actually looks, and makes audience changes take effect on media immediately. Defaulting everything to Only me means nothing is shared until the user chooses to share it.

## Consequences
- If an author's instance is offline, their text still shows on peer instances but their media doesn't.
- Deleted or narrowed posts can't be truly recalled from people who already saw them; the app warns rather than promising otherwise.
- If a future Facebook export includes per-post privacy, mapping it to these levels can be its own story.
- Deferred: addressing a post to selected communities, and named groups of connections.
