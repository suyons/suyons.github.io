---
title: "Database Schema Design - A Session That Meant Two Things, and a Permission Bit That Could Lie"
date: 2026-12-10
draft: false
tags: ["postgres", "schema-design", "naming", "permissions", "database-design"]
categories: ["Databases"]
description: "Drafting a new schema version for login and multi-tenancy surfaced two separate problems: the word 'session' meant two different things in the same codebase, and a permissions bitmask could end up claiming rights the server would actually refuse."
showToc: true
---

Drafting a new schema version for login and tenant access turned up two problems that had nothing to do with each other except that both would have confused the next person to read the schema: a word doing double duty, and a column that could disagree with reality.

## One word, two meanings

The app already had a "session" - a group of screens watching a flight replay together. Adding login introduced a second thing people instinctively call a session, or a token. My first pass named the login record a token, because that's the generic term. The owner pushed back: the server issues a random ID that gets looked up server-side on every request, not a self-contained signed JWT a client can decode. Calling it a token implied a property it didn't have.

So the login record became a login session - always written out in full, never shortened to "session" - and the existing playback concept got matching, equally explicit names so the two are distinguishable by name alone, not by context:

```text
// Before
flight_playback_session.session_number

// After
flight_playback_session.playback_session_number   -- short code a person reads off a screen
account_login_session.login_session_id            -- long random secret, never shown
```

The suffix convention does some of the work on its own: `_number` is something a human reads and might type into a support ticket, `_id` is something only machines pass around. Once that split existed, a reviewer can tell from the column name alone whether a value is safe to log. The glossary got updated before any code did, because the project's own rule is that a term gets registered before it's allowed to appear in a schema - which sounds bureaucratic until you're the second engineer trying to figure out if "session" in a given file means the replay group or the login record.

## A permission bitmask that could claim more than it had

Permissions for each resource type collapsed into a single 32-bit integer, two bits per target - read and write. An earlier draft had a full insert/select/update/delete set per target; the owner cut it to plain read/write once it was clear nothing in the app distinguished insert from update in practice. Fewer bits, less to get wrong:

```text
FDR read   = 0x00000010
FDR write  = 0x00000020
check      = (permission_mask & bit) != 0
```

Reviewing it surfaced two separate ways this column could lie to a future reader.

The first: the application also enforces a tenant rule on top of the stored bits - a non-operator tenant can never get write access to operator-owned data, no matter what the mask says. If the mask is allowed to store a value the tenant check would override anyway, the column stops meaning "what this account can do" and starts meaning "what this account can do, unless the other rule kicks in" - a much harder thing to reason about from a single `SELECT`. The fix was to reject that mask at save time: a write that would try to grant a non-operator tenant write access to operator-only data gets rejected before it's ever persisted, so the stored value and the enforced value can't diverge. The per-request tenant check stays in place, but now it's a safety net for a case that shouldn't be reachable, not a second source of truth.

The second: bit positions are a contract the moment the first row is written. Renumber `FDR write` from `0x00000020` to something else later, and every existing stored account silently gets reinterpreted - nobody has to touch a row for its meaning to change out from under it. The fix was procedural rather than clever: one constant table defined in exactly one place on the server, a hard "never renumber, only add" rule, and a short spec document that pins the actual values (`FDR write === 0x00000020`) so a future PR reviewer has something concrete to check a change against. The UI never sees the integer at all - screens get a `canRead` / `canWrite` boolean pair per target, computed server-side, so a frontend bug can't misread a raw bitmask either.

## Outcome

Both changes landed in the design documents and glossary and were committed locally - the running code still uses the old names and the older permission shape until a dedicated rename lands. Nothing here shipped yet, which is its own small lesson: catching a naming collision or a self-contradicting column in the design doc is a lot cheaper than catching it in a migration.

## Takeaways

- If two different things get called by the same word, rename the newer one before it ships - not after someone writes a bug report that uses the word to mean the wrong one. A suffix convention (`_number` vs `_id`) can carry meaning on its own, cheaply.
- A stored value that can be overridden by a runtime rule is a value that can lie. If another layer can override a column, make the column's write path reject anything that layer would have overridden anyway - don't let the two layers disagree and call the second one a safety net.
- Treat bit (or enum, or code) positions as a public contract the moment they're first persisted. One canonical constant table, a no-renumber rule, and a short pinned-values spec cost less than finding out a renumber silently changed what every stored account can do.
