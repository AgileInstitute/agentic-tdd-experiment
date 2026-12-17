# ADR 2: ActivityPub, not AT Protocol

Backfilled 2026-08-01 — decision predates this log.

## Context
The app is a federated journaling/social platform: communities are self-hosted on individual servers, and users can belong to multiple communities with a combined feed. A federation protocol is needed to let independently-hosted communities interoperate.

## Options Considered
- **AT Protocol** — built around portable, DID-based identity that isn't tied to any single server, which decouples an account from its hosting server but adds significant protocol complexity (identity resolution, portable data repos) not otherwise needed here.
- **ActivityPub** — W3C standard, server-to-server federation model where identity is tied to the home server. Simpler protocol surface, and a natural fit for a self-hosted-community deployment model where the server is already the unit of hosting and administration.

## Decision
ActivityPub.

## Why
The self-hosted-community model already anchors identity to a home server, so AT Protocol's portable-identity machinery solves a problem this architecture doesn't have, at a real complexity cost. The server-loss risk that portable identity would otherwise mitigate is instead addressed separately via local incremental backups (see ADR 3).

## Amendment (2026-12-17): Journal-only federation

### Context
Accepting posts from arbitrary ActivityPub software (Mastodon, Pleroma, Misskey, etc.) means handling each one's slightly different shape of ActivityStreams JSON, and trusting content from servers we know nothing about. Interop with those apps isn't a product goal.

### Options Considered
- **Open federation** — accept any ActivityPub server; maximum reach, but every app's quirks become our problem.
- **Self-reported software check** — accept only servers whose NodeInfo (or our `generator` field) says "Journal"; filters honest non-Journal servers, but is trivially spoofed.
- **Per-instance allowlist** — each instance's admin approves specific Journal instance domains; stops impostors as well.
- **Signed (authorized) fetch** — require signed GETs from allowed instances even to read public actors and posts.

### Decision
Keep ActivityPub, but federate only with other Journal instances: an admin-approved instance allowlist, backed by a self-reported software check. Anything else is refused — e.g. a `Follow` from a Mastodon user gets an explicit `Reject`, not silence. All incoming content is still sanitized on write, since an allowed instance can be buggy or compromised.

### Why
Narrows inbound input to one known format, which is what makes a fixed, versioned post format practical. ActivityPub still provides standard HTTP signatures, WebFinger discovery, and existing libraries, and leaves the door open to wider interop later without a protocol change. The cost is that Mastodon and other fediverse users can't follow or reply to Journal users.
