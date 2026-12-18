# Story Map

See `docs/working_agreement.md` for the format: themes (`## N. Theme name`) grouping numbered stories (`### N.M Headline`), each with a description and `- [ ] started` / `- [ ] done` checkboxes. Spikes are stories tagged `(spike)` in the headline. Completed stories move to `story_archive.md` during periodic retrospectives.

Not yet a positionally-prioritized story map (no release/priority axis) — flat themes/stories for now. Revisit once we need to be more selective about scope for a Minimal Lovable Product.

## 1. Facebook Import

### 1.1 Parse a Facebook data export (spike)
Investigate whether/how we can parse a Facebook data export archive into structured data the app can use.
- Examples:
  - Given a real Facebook export, identify the format (JSON/HTML) and locate where post content lives
  - Extract text and timestamp for a handful of posts
  - Document findings (format, structure, gotchas) for the team to design against

- [x] started
- [x] done

### 1.2 Import and display a text-only post
A user can import a single text-only post from a Facebook export and see it on their journal.
- Examples:
  - A text post "Had a great day today!" from the export becomes a post in the app with that text
  - The imported post appears on the user's timeline
  - A post with only text (no photos/links) imports cleanly

- [x] started
- [x] done

### 1.3 Repair mis-encoded characters on import
Facebook's export mis-encodes non-ASCII text (UTF-8 bytes double-encoded as Latin-1 before JSON-escaping, e.g. "pâté" comes through as "pÃ¢tÃ©"). We repair this once at import time so every downstream consumer (display, future search, federation) sees correct text.
- Examples:
  - A post containing "pÃ¢tÃ©" in the raw export is stored/displayed as "pâté"
  - A post with only plain ASCII text is unaffected by the repair
  - Correctly-encoded text (e.g. from a future export where Facebook has fixed the bug) is left untouched, not mangled by a false-positive "fix"

- [x] started
- [x] done

### 1.4 Import a post with a photo
A user can import a Facebook post that has an uncaptioned (or captioned) photo attachment and see it on their journal, not have it silently skipped.
- Examples:
  - A post with one photo and no caption text imports and displays the photo
  - A post with one photo and caption text imports both
  - A post with multiple photos imports all of them
- Note: the importer resolves each photo's path against an explicit `export_root` argument (see 1.9), not one it derives itself from the JSON file's location.

- [x] started
- [x] done

### 1.5 Import a link-share post
A user can import a Facebook post that's just a shared link (no photo) and see it on their journal.
- Examples:
  - A post whose only attachment is `external_context.url` imports with that URL
  - A link share with added commentary text imports both the text and the link

- [x] started
- [x] done

### 1.7 Prefer backdated_timestamp for post date
When a post's `data` includes a `backdated_timestamp`, it reflects when the post actually happened, not when it was entered into Facebook — we should display that instead of `timestamp` when it's present.
- Examples:
  - A post with both `timestamp` and `backdated_timestamp` displays using `backdated_timestamp`
  - A post with only `timestamp` displays using `timestamp`, as today

- [x] started
- [x] done

### 1.8 Guard imported posts against injected code
Facebook export content is untrusted input. During conversion (1.11), plain text is escaped and wrapped as HTML, so nothing in a post's text, captions, or link commentary can run as script when displayed.
- Examples:
  - A post whose text contains `<script>alert(1)</script>` displays as inert text, not an executing script
  - A post whose text contains a SQL injection payload (e.g. `'; DROP TABLE posts; --`) is stored and displayed as literal text, with no effect on the database
  - Ordinary text containing HTML-special characters (e.g. "5 < 10 && cats > dogs") displays correctly, not double-escaped
  - Photo captions and link commentary get the same protection
- Tasks:
  - Build the escaping as a reusable module shared with the composer (6.1). Allowlist sanitizing of HTML from peer instances belongs with federation (2.2).

- [ ] started
- [ ] done

### 1.9 Receive and extract an uploaded Facebook export
A user's Facebook export archive (a zip, already present on disk — e.g. via a local path a script points at, not yet a web upload form) is extracted to app-controlled storage, giving the importer a real export root to resolve media paths against instead of assuming a pre-unzipped directory exists somewhere.
- Examples:
  - Given a valid Facebook export zip, the app extracts it to app-controlled storage and yields the resulting export root path
  - The importer's entry point receives both the post JSON path and the export root explicitly, rather than deriving one from the other by an assumed directory depth
  - An archive that isn't a valid Facebook export (corrupt zip, missing `posts/your_posts_1.json`) fails clearly rather than partially extracting
  - After a successful import, photos and videos are copied into app media storage, then the server's copy of the archive (the uploaded zip and its extracted files) is deleted (ADR 4: no duplicate copy kept). The user's own copy on their computer is untouched.
  - A failed import leaves no partial documents behind and still deletes the server's copy of the archive
- Note: a web upload endpoint for the archive itself is out of scope here — this story is just extraction + handing the importer a real root. Upload UI can be its own later story if we need one.

- [ ] started
- [ ] done

### 1.11 Convert a Facebook export into Journal documents
Every post in a Facebook export becomes a Journal document (ADR 4): core fields for anything any source could have, `ext.fb` for Facebook-only details, and nothing silently dropped. Scope is everything found in Rob's export; any field or post type not seen before is raised with Rob instead of guessed at.
- Examples:
  - A text-only post becomes a `Note` with escaped `content` and `published` from `timestamp`
  - Mis-encoded text ("pÃ¢tÃ©") is repaired to "pâté" during conversion; correctly-encoded text is left untouched (carried over from 1.3)
  - A post with a `backdated_timestamp` gets it as `startTime`, alongside `published` (carried over from 1.7)
  - Photos and videos become ordered `attachment`s with their own captions and dates; photos from the same album share a `context`
  - A Reel becomes an ordinary video post
  - A link share becomes a `Link` attachment, with any commentary in `content`
  - A post whose only content is Facebook's generated `title` uses it as `content`, flagged `ext.fb.generated: true` (replaces 1.6)
  - A memory post keeps its own text and date, shows the original's photos once, and stores the original's date text in `ext.fb.original_date_text` (replaces 1.10)
  - Tagged people become name-only `Mention` tags; places become `location`
  - Facebook-only details (feelings, reactions) go under `ext.fb`
  - Each document records `ext.fb.id`, so importing the same export twice creates no duplicates
  - Fields the converter doesn't map are kept verbatim, per post, in `ext.fb.unmapped`
  - Each import produces a report listing unmapped keys and how many posts had each
- Notes:
  - Supersedes the prototype `posts`/`photos` tables and `Importer` (1.2–1.5, 1.7). Those tables hold dev data only, so they're dropped rather than migrated; re-import instead.
  - Documents go in a `documents` table (JSON `body` plus generated columns) and photos/videos in a `media` table, per ADR 4's physical storage section. The unique index on `fb_id` is what enforces no-duplicate re-imports.
  - Unit tests concentrate on the `ext.fb` fields, `ext.fb.unmapped`, idempotency, and the report.

- [ ] started
- [ ] done

### 1.12 Choose an audience for imported posts
Before an import runs, the user decides who can see the imported posts (ADR 5). Facebook's export carries no per-post privacy, so nothing is shared unless the user chooses to.
- Examples:
  - With no choice made, every imported post is Only me
  - The user can pick one audience for the whole import (e.g. Connections)
  - The user can add rules by date range or post type (e.g. before 2015 → Only me, the rest → Connections), with a count per rule before confirming
  - Imported posts are recorded as one audience batch, marked as an import default, so they can be found or undone later with the bulk tool (9.5)
- Note: uses the same audience-assignment object as 9.5, scoped to this import.

- [ ] started
- [ ] done

## 2. Federation

### 2.1 Get discoverable and exchange one activity with a real server (spike)
Investigate what's needed to make our app speak ActivityPub with the outside world, starting from zero.
- Examples:
  - Our server exposes a WebFinger endpoint that resolves a handle like @rob@example.com to an actor document
  - The actor document includes inbox/outbox URLs and a public key
  - Successfully send or receive one signed activity to/from a second Journal instance (ADR 2 amendment: Journal-only federation)
  - Document what we learned: what's required, what's optional, where the friction is
- Spike prep (this reaches the open internet, unlike the Facebook import work — sort out before running any code):
  - [x] Decide where the app will actually run/be reachable from — cloud VM/host vs. local machine + temporary tunnel (ngrok/cloudflared). Rob's old local VM tool is gone/obsolete, needs re-evaluating. **Decision: Fly.io** (persistent-volume-backed VM; Ruby/Sinatra-friendly, cheap hobby tier, handles SQLite persistence via a mounted volume).
  - [ ] Decide on a domain or subdomain for the app's ActivityPub actor identity. Rob has two professional domains (one on SquareSpace, one on Blogger.com) — neither supports app hosting directly, so this likely means a subdomain's DNS pointed elsewhere (a VM or cloud host), not hosting on either platform itself.
  - [ ] Stand up a second, disposable Journal instance to federate with (replaces the earlier test-Mastodon-account item)
  - [x] If using a tunnel: spin it up only for the spike session and tear it down after — no standing exposed port. **N/A** — Fly.io hosting means no tunnel is needed.
  - [ ] Confirm no real secrets/keys get committed — spike-generated keypairs only, gitignored like the export archive was
  - [x] Decide whether the internet-facing portion runs in something isolated (VM/container) vs. directly on Rob's main machine. **Resolved by the Fly.io decision above** — runs on Fly's infrastructure, not Rob's machine.

- [x] started
- [ ] done

### 2.2 Federate only with approved Journal instances
An instance accepts activities only from Journal instances its admin has approved, and explicitly refuses everything else (ADR 2 amendment).
- Examples:
  - An activity signed by an approved Journal instance is accepted
  - An activity from an unapproved Journal instance is refused
  - A `Follow` from a non-Journal server (e.g. Mastodon) gets an explicit `Reject`
  - An activity with a missing or invalid HTTP signature is refused, even from an approved domain
  - HTML content in an accepted activity is allowlist-sanitized before it's stored

- [ ] started
- [ ] done

### 2.3 Move an account to another Journal instance
A user can move to a new home instance while the old one is still running, and peers follow them to the new address (ADR 4).
- Examples:
  - The old instance sends a signed `Move`; peer instances update the user's home and keep following them
  - The user's documents arrive on the new instance (e.g. via a backup, 7.3) with their `uid`s unchanged, and their URIs now resolve there
  - A `Move` not signed by the user's current home instance is ignored
- Note: moving after the old instance has died is deferred (see 7.4).

- [ ] started
- [ ] done

### 2.4 Show a post's media through the viewer's home instance
Delivered posts carry only media URLs; photos and videos are fetched when someone views the post, through the viewer's own instance, so the author's instance can check the audience every time (ADR 5).
- Examples:
  - Viewing a peer's photo post loads the photo via the viewer's home instance, which fetches it with a signed request naming the viewer
  - A viewer outside the post's audience gets no media, even with the URL
  - After the author narrows a post's audience, removed viewers can no longer load its media, even before the `Update` arrives
  - If the author's instance is offline, the post's text still shows and its media shows as unavailable
  - The viewer's instance caches fetched media briefly and drops it on `Update`/`Delete`

- [ ] started
- [ ] done

## 3. UI

### 3.1 Evaluate approaches for smartphone-friendly rendering (spike)
Investigate how to render the app well on phone screens, the way SquareSpace adapts output for desktop vs. mobile.
- Examples:
  - Document the responsive-CSS approach (single HTML output, layout adapts via media queries) and what it requires
  - Document server-side device-adaptive rendering (different templates/views based on User-Agent) and what gem/library it would need beyond Sinatra
  - Compare tradeoffs (complexity, consistency, maintainability) between the two
  - Recommend a direction to build against

- [ ] started
- [ ] done

### 3.2 Make the app installable as a PWA
Users can install the app to their phone's home screen and launch it in an app-like window (no browser chrome), via a web app manifest and service worker — same web app, no native app needed.
- Examples:
  - Visiting the app on a supported mobile browser offers "Add to Home Screen"; launching from that icon opens without the browser's address bar/tabs
  - The app's icon, name, and theme color (set via the manifest) show correctly when installed
  - Previously visited pages/assets remain viewable when the phone goes offline, via the service worker's cache

- [ ] started
- [ ] done

### 3.3 Correct a photo's date after import
Users can set or correct a photo's date directly in the app (e.g. the South Korea 1995 album, where 12 of 14 photos read Dec 2018/Jan 2019 scan dates and only 2 carry the true 1995 dates).
- Examples:
  - A user can open a photo and set or correct its date
  - Each photo in a multi-photo post/album can be corrected independently, since scan-date artifacts don't affect every photo in the album the same way
  - The corrected date is reflected wherever that photo's date displays

- [ ] started
- [ ] done

## 4. Host monetization

## 5. Search

## 6. Journal Entries

### 6.1 Write and publish a text-only journal entry
A user can compose a new text-only journal entry directly in the app (not imported from Facebook) and see it appear on their timeline.
- Examples:
  - A user types "Had a great day today!" into the composer and publishes it; it appears on their journal with that text
  - Publishing captures the current time as the entry's timestamp
  - Submitting an empty or whitespace-only entry is rejected, not published
  - A new entry gets the user's default audience (Only me unless they've changed it, 9.3)
- Note: the entry is stored as a Journal document (ADR 4), with its text escaped by the module from 1.8.

- [ ] started
- [ ] done

### 6.2 Reply to a post
A user can reply to a post they can see, and the reply is visible to exactly the original post's audience (ADR 5).
- Examples:
  - A reply to a Connections post is visible to the original author's connections, not the replier's
  - A reply never reaches anyone outside the original post's audience, even people connected to the replier
  - If the original post's audience is later narrowed, its replies follow the new audience

- [ ] started
- [ ] done

### 6.3 Re-share a post
A user can re-share a post they can see to an audience no wider than the original's (ADR 5).
- Examples:
  - A Community post can be re-shared to Community or narrower, but not to Public
  - The audience picker only offers levels no wider than the original's
  - If the original post's audience is later narrowed, the re-share narrows with it

- [ ] started
- [ ] done

## 7. Backups

### 7.1 Evaluate backup format and scheduling options (spike)
Investigate how to implement the automated incremental/differential local backups decided in ADR 3, and where/how they'd be produced.
- Examples:
  - Document candidate backup formats (full DB dump vs. per-record diff vs. append-only changelog) and their tradeoffs for an incremental scheme
  - Document where backups are stored (local filesystem path, configurable location) and retention policy options
  - Document scheduling approaches (cron, in-app background scheduler) suited to a Sinatra app
  - Recommend a direction to build against

- [ ] started
- [ ] done

### 7.2 Take an automated incremental backup of a user's data
A user's data is backed up automatically and incrementally, capturing only what's changed since the last backup rather than a full dump each time.
- Examples:
  - A user's first backup captures a full snapshot of their posts
  - A later backup captures only data changed since the previous backup (new/edited posts), not everything again
  - Backups run automatically on the configured schedule without manual action

- [ ] started
- [ ] done

### 7.3 Restore a user's data from local backups
A user (or the app on their behalf) can reconstruct their data from a full backup plus its chain of incremental backups.
- Examples:
  - Restoring from a full backup plus its incremental chain reconstructs all posts as they existed at backup time
  - Restoring recovers a user's data onto a fresh server after their original home server is gone — the scenario ADR 3 exists to address
  - Attempting to restore from a corrupted or incomplete backup chain fails clearly rather than silently producing partial data

- [ ] started
- [ ] done

### 7.4 Back up a user's data to cloud storage
A user's backups (7.2) also go to cloud storage they control, off their home server, so their journal survives even if that server disappears before they can move.
- Examples:
  - A user connects a cloud storage destination and their scheduled backups are copied there as well as kept locally
  - A backup copied to the cloud can be restored onto a different Journal instance (7.3) after the original home server is gone
  - A failed upload (expired credentials, destination full) is reported to the user rather than silently skipped
- Note: account moves currently require the old home server to be running to sign the `Move`. Restoring from a cloud backup after a server dies gives the user their data back, but not their identity or followers — that's deferred.

- [ ] started
- [ ] done

## 8. Privacy

### 8.1 Map GDPR obligations for a federated journal (spike)
Investigate what GDPR would ask of an instance that holds EU users' personal posts and photos, and where federation makes that harder than on a single server.
- Examples:
  - List the GDPR rights that apply to a user's journal data (access, correction, export, deletion) and which ones the app already covers or would need
  - Document what happens to a post deleted here after copies have federated out: what ActivityPub `Delete` can and can't guarantee
  - Distinguish a single-person self-hosted instance from one where other people sign up, and what changes between them
  - Recommend whether this needs an ADR, follow-up stories, or nothing yet

- [ ] started
- [ ] done

### 8.2 Let a community admin restrict outside connections
A community's admin can choose whether its members may connect with people outside the community, or only with fellow members.
- Examples:
  - With the restriction on, a member's connection request to someone outside the community is refused, with a message saying it's community policy
  - With the restriction off (the default), members connect across communities as usual, subject only to the instance allowlist (2.2)
  - Turning the restriction on doesn't silently break existing outside connections; the admin is told how many exist and chooses whether to keep or remove them
- Deferred: not planned for now. By default connections cross communities whenever the two servers allow each other. Revisit if a community asks for tighter control.

- [ ] started
- [ ] done

## 9. Connections & Audience

### 9.1 Connect with someone on another Journal instance
Two users become mutually connected: one offers, the other accepts (ADR 5). This replaces one-way following.
- Examples:
  - Alice sends Bob a connection request; once Bob accepts, each sees the other's Connections posts
  - Bob declining, or ignoring the request, leaves them unconnected, and Alice sees no more than before
  - Alice and Bob on different instances can connect as long as the two instances allow each other (2.2)
  - Either person can remove the connection, and Connections posts stop reaching the other

- [ ] started
- [ ] done

### 9.2 Join a community
A user can join a community on any allowed instance, and members see each other's Community posts (ADR 5).
- Examples:
  - After Bob joins Alice's community, he sees Community posts from its members
  - Joining a community doesn't connect Bob with any of its members
  - After leaving, Bob no longer sees that community's posts

- [ ] started
- [ ] done

### 9.3 Choose who can see a post
When writing a post, the user picks one of the five audience levels: Only me, Specific people, Connections, Community, or Public (ADR 5).
- Examples:
  - A post set to Only me is visible to no one else
  - A post set to Specific people is visible only to the chosen people
  - A Public post is visible to users on any allowed Journal instance, and to no one who isn't logged in
  - The picker starts on the user's default audience, which they can change in their settings (initially Only me)

- [ ] started
- [ ] done

### 9.4 Change a post's audience after posting
A user can widen or narrow a post's audience after it's been posted (ADR 5).
- Examples:
  - Widening delivers the post to the newly included people
  - Narrowing first warns that people who already saw the post may have copies
  - After narrowing, instances that still have recipients get an `Update`, and instances with none left get a `Delete`

- [ ] started
- [ ] done

### 9.5 Change the audience of many posts at once
A user can filter their posts, preview the matches, and set a new audience for all of them in one step, with undo (ADR 5).
- Examples:
  - Filters include date range, source (imported or written here), current audience, how the audience was set (e.g. import default), post type, album, tagged person, and text
  - The preview shows how many posts match and a sample before anything changes
  - Applying the change follows 9.4: widening delivers, narrowing warns first
  - "Undo last change" restores each post in that batch to its previous audience
- Note: the same audience-assignment object backs the import-time choice (1.12).

- [ ] started
- [ ] done

### 9.6 Link a tagged name to a person
A name-only tag (e.g. from a Facebook import) can be linked to a Journal user, with the author confirming before that person gains any access (ADR 5).
- Examples:
  - Linking "Jane Doe" to Jane's account updates the tags on every post that names her
  - If any of those posts list Jane as Specific people, the author is asked to confirm before Jane can see them
  - Until a name is linked, it grants no one access to anything

- [ ] started
- [ ] done

### 9.7 Share a post with selected communities
A user who belongs to several communities can address a post to some of them but not others.
- Examples:
  - A post addressed to the hiking club and family communities is visible to their members, not to the work community's
- Deferred: not planned for now (ADR 5).

- [ ] started
- [ ] done

### 9.8 Share a post with a group of connections
A user can name a group of their connections (e.g. "Close family") and address posts to it.
- Examples:
  - A post addressed to "Close family" is visible only to connections in that group
- Deferred: not planned for now (ADR 5).

- [ ] started
- [ ] done
