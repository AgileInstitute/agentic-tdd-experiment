# ADR 4: Store posts as versioned Journal documents, converted once on import

Decided 2026-12-17.

## Context
The prototype converts a Facebook export into relational `posts`/`photos` tables, dropping anything the importer doesn't recognize — stories 1.6, 1.7, and 1.10 each exist because data had been silently lost. The app also needs a single shape for posts that come from Facebook imports, from the in-app composer (6.1), and from peer Journal instances (ADR 2 amendment), and that shape has to be served over ActivityPub. We don't want to keep duplicate copies of a user's data.

## Options Considered
- **A. Raw archive + index** — keep the unzipped export, index posts, translate on every display. Least import work; sorting and search across posts get awkward.
- **B. Raw FB JSON per row, translated on read** — nothing is ever lost, but translation runs on every read and every federation send, Facebook's quirks (mis-encoding, unversioned format) live in the database permanently, and the table holds a different row shape per source.
- **C. Convert once on import into one versioned document format** — one model and one renderer for every source; loss is limited to converter bugs, mitigated below.

## Decision
Option C. Every post, whatever its source, is stored as a **Journal document**: a subset of ActivityStreams 2.0 plus our own extensions. The original export is discarded after a successful import; a user who wants to keep it keeps their own copy outside the app.

### Document format
```json
{ "schema": "journal/1",
  "generator": { "app": "journal", "version": "0.4.2" },
  "uid": "7f3c…",
  "type": "Note",
  "published": "2018-05-16T19:53:00Z",
  "content": "<p>…</p>",
  "ext": { "fb": { "id": "…" } } }
```
- **Compatibility keys on `schema`, not app version.** `generator` is for diagnostics and working around a specific release's bugs.
- **Readers ignore fields they don't know** (forward compatibility).
- **A field never changes meaning.** A breaking change bumps the schema (`journal/2`), and a converter upgrades older documents when read (backward compatibility).

### Core fields vs. extensions
- A concept any source could have goes in a core ActivityStreams field: text (`content`), entry time (`published`), "happened at" time (`startTime`), photos/videos and their captions and dates (`attachment`), links, albums (`context`), place (`location`), tagged people (`tag` Mention, name only until linked to a `uid`).
- A concept that exists only because Facebook generated it goes in `ext.fb.*` — e.g. generated-title flag, a memory post's original date text, "feeling…", reactions, Facebook's privacy setting.
- `ext.fb.id` records the Facebook post id, making imports idempotent: re-importing (to fix a converter bug, or from a newer export) never duplicates posts.
- Any field the converter doesn't map is copied verbatim, per post, into `ext.fb.unmapped`, and each import produces a report of unmapped keys. Nothing is silently dropped, and only unmapped data is ever kept raw.

### Identity
- Every user and post has a permanent `uid` (UUID). Documents store `uid`s, never full URIs.
- ActivityPub URIs are derived at serve time from the user's current home server: `https://{home}/users/{uid}`.
- A user can move to another Journal instance via a `Move` signed by the old home server, so moving requires the old server to be running. Moving after a server has died is deferred (see story 7.4).

### Content safety
All input — Facebook exports, the composer, peer instances — is untrusted. Plain-text sources are escaped and wrapped as HTML; HTML from peers is allowlist-sanitized on write. Templates still escape on output.

### Physical storage
- Same stack as the prototype: Sequel + SQLite. Sequel also supports Postgres, so moving a busy community instance off SQLite later is mostly configuration, not a rewrite.
- Hybrid schema: posts are JSON documents; everything else stays relational.
  - `documents` — `uid` plus `body` (the Journal document as JSON text), with SQLite generated columns computed from `body` (e.g. `published`, `start_time`, `author_uid`, `fb_id`, `schema`). They're indexes derived from the document, not a second copy of it. A unique index on `fb_id` enforces idempotent imports.
  - `users`, `instances` (federation allowlist), `follows` — ordinary relational tables keyed by `uid`.
  - `media` — file path and checksum per photo/video; the files themselves live on disk (the server's persistent volume), not in the database.
- The prototype's `posts`/`photos` tables and their migrations are removed.

## Why
One model removes per-source branching from rendering and federation, and serving a post to a peer is the stored document with URIs filled in. Facebook's quirks are confined to a single, heavily unit-tested converter rather than leaking into every read. Schema versioning gives a disciplined path for format change, and `ext.fb.unmapped` plus the import report give option B's no-loss property without keeping a duplicate copy.

## Consequences
- The prototype's `posts`/`photos` tables and `Importer` are superseded. Migrating to Journal documents is its own story.
- Facebook conversion is built as one story covering everything in Rob's export; unrecognized fields or post types are raised with Rob rather than guessed at.
- Incremental backups (7.2) reduce to querying documents changed since the last backup.
- Default audience (`to`) for imported and composed posts is still open.
