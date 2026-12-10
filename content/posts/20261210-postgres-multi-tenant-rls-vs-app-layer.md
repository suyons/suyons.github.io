---
title: "Multi-Tenant Architecture - Declining Row-Level Security Moves the Guarantee Into the App"
date: 2026-12-10
draft: false
tags: ["postgres", "multi-tenant", "row-level-security", "access-control", "database-design"]
categories: ["Security"]
description: "An internal single-tenant app had to open up to outside organizations. Shared tables with a tenant column won easily; the harder call was whether Postgres Row-Level Security should back it up, and why the owner said no."
showToc: true
---

An internal tool built for one operator was about to get its first outside tenants: each new organization would see only its own data, while the original operator still needed to see everything. That's a two-level access rule, not an open-ended multi-tenant one, and it narrows which isolation pattern actually fits.

## Three patterns, one real constraint

The usual menu is shared tables with a tenant column, one schema per tenant, or one database per tenant. Schema-per-tenant was out fast: the operator's "see everything" view would have to `UNION` across every tenant's schema, and every migration would need to run N times instead of once. A database or deployment per tenant only earns its overhead when tenants can't reach a shared server - here they connect over a VPN to one, so that constraint didn't apply. Shared tables with a `tenant_number` column won by elimination more than by merit.

Two details from the product owner shrank the problem further before any schema got written. Only the operator uploads data - raw flight files go through a tool only the operator runs, so tenant-written rows don't exist yet as a case to handle. And reference data derived from that upload is operator-owned by definition, so a chunk of the schema needs no tenant column at all. Fewer tables need the rule, which means fewer places to get it wrong.

## Row-Level Security, declined

Postgres can enforce the filter itself. A policy on a table hides rows that don't match, even from a query that forgot its `WHERE`:

```sql
CREATE POLICY tenant_read ON flight_sortie_meta
  USING (
    current_setting('app.is_operator', true) = 'true'
    OR tenant_number = current_setting('app.tenant_number', true)
  );
```

I proposed this as a second net under the application-level check, cheap insurance against the one query that someone writes without going through the shared access layer. The owner turned it down on principle: the database's job is storage, full stop, and every access decision belongs in the application. That's a defensible position - it keeps one layer responsible for one thing - but it has a real cost. With no database-level backstop, a single missed filter in the app is a full tenant data leak, not a leak caught by a second layer. The design has to make that mistake hard to make, not just possible to catch.

## Making the single guard reviewable

With the database out of the enforcement business, the goal became: one place to audit, not one policy to trust.

- A single helper takes the caller's tenant and returns the tenant IDs they're allowed to see. Every read path - REST handlers, background jobs, exports - calls through it instead of building its own filter.
- Stored files (the uploaded flight data) are streamed through the server rather than served directly by the web server, so the same tenant check that guards a database row also guards a file path. Skipping this would have left a static-file route as the one door Postgres-style RLS would have covered but a REST-only review wouldn't.
- The one I would have missed without a second pass: live data pushed over WebSockets. It had been broadcasting flight updates to every connected screen, tenant or not, because nobody had thought of a socket push as a "read path" in the same sense as an HTTP GET. It needed per-tenant rooms and a filtered initial snapshot, the same rule applied through a different mechanism.
- A playback session (a group of screens watching a flight together) is owned by its creator's tenant, full stop - not derived from which flights happen to be inside it. Deriving ownership from contents would have forced a separate rule against mixing flights from two tenants inside one session; pinning ownership to the creator sidesteps that rule entirely.

## Outcome and the open risk

This landed as a written plan, not code yet - the owner asked to hold implementation until the schema settled. Declining a database-level safety net isn't wrong, but it's a trade a team should make with its eyes open: the real backstop becomes a single choke point in application code, plus a test suite that tries every read path as a non-operator tenant and asserts it gets back only its own rows. The WebSocket case is the one worth remembering on your own systems - it's easy to audit every REST route for a tenant filter and never think to ask the same question about a push channel.

## Takeaways

- A two-level access rule ("operator sees all, everyone else sees their own") is simpler than general multi-tenancy and doesn't need schema-per-tenant or RLS to be correct - but it still needs discipline somewhere.
- If you decline a database-level enforcement layer, you're choosing a single point of failure in application code. Make that point small, shared, and covered by a test that actively tries to break it.
- Audit push channels (sockets, broadcasts, SSE) with the same seriousness as request/response routes. They don't look like "reads" until they leak data to the wrong screen.
