---
title: "MySQL Troubleshooting - The 500-Value IN Clause Wasn't the Query That Needed Fixing"
date: 2026-12-04
draft: false
tags: ["mysql", "slow-query-log", "performance", "pagination", "sql"]
categories: ["Databases"]
description: "A slow query log's scariest-looking shape, a composite IN clause with about 500 pairs, turned out to be unremarkable. A boring COUNT-then-SELECT pagination pattern and a filter-less scan of a backup table were where the actual time went."
showToc: true
---

Pulling a week and a half of the slow query log off an internal document-management system, `long_query_time` set to 2 seconds, gave 26 distinct query shapes and 144 executions in the 2-to-10-second range, nothing past 10. Nobody was paging anyone. But 144 executions across 26 shapes is a small enough list to actually read, and reading it top to bottom instead of just sorting by max time changed which query I'd have fixed first.

## The query I assumed was the problem

One shape jumps out from the rest on sight:

```sql
select * from doc_revisions
where (factory_code, owner_id) in (
  (?), (?), (?), (?), (?), (?), (?), (?), (?), (?), (?), (?), (?), (?), (?),
  -- ... about 500 pairs total
)
```

Roughly 500 `(factory_code, owner_id)` pairs in one `IN` clause, normalized down to around a thousand `?` placeholders in the log. That's the kind of query that looks like it should be the headline finding: parsing a statement that size isn't free, and a composite-key `IN` list that large usually means someone built a WHERE clause by concatenating IDs instead of joining against a temp table.

It ran once in the whole window. 2.7 seconds. Solidly mid-pack - slower than a clean indexed lookup, nowhere near the worst thing in the log. If I'd fixed this first because it looked the ugliest, I'd have spent effort on the one query that, on this table, with this data, wasn't actually costing anything unusual.

## Where the time actually went: a COUNT and a SELECT, asked twice

Two shapes share an identical `WHERE` clause - one is `COUNT(*)`, the other is `SELECT *`:

```sql
select count(*) as total_count from training_assignments
where factory_code = ? and training_status in (?) and created_at between ? and ? limit ?;

select * from training_assignments
where factory_code = ? and training_status in (?) and created_at between ? and ? limit ?;
```

The `COUNT` ran 63 times, averaging 2.9 seconds; the `SELECT` ran 13 times, averaging 3.0 seconds. Together that's 76 of the 144 slow executions in range - 53% of everything in the log, from one filter shape repeated over and over. The first recorded execution of each is about 1.2 seconds apart, and the last recorded execution of each is about 2.2 seconds apart, which is consistent with (though, from aggregated first/last timestamps alone, not proof of) a pagination screen asking for "how many total rows match" and "give me this page" as two separate round trips against the same filter, every time someone opens or re-filters the list.

The same pattern shows up on three more filters - matching by a partial user ID, a document number, an owner ID - each as its own COUNT/SELECT pair, which is most of why the shape count sits at 26 instead of something smaller: it's roughly five or six filters, each counted twice.

Doubling an unindexed scan isn't exotic, but it's the kind of cost that's easy to miss precisely because no single execution looks alarming. Nothing here hit the 6-second range. It just happened 76 times.

## The actual slowest pair, and why it's worse than the scary one

A different COUNT/SELECT pair, filtering on a single column against a "latest revision" view:

```sql
select count(*) as total_count from doc_latest_revisions where factory_code = ?;
select * from doc_latest_revisions where factory_code = ?;
```

Only three executions each, but averaging 5.6 and 6.2 seconds - the two slowest shapes in the entire log, both roughly double the 500-pair `IN` query's runtime, off a filter with exactly one predicate. A composite-key lookup with 500 explicit values did better than a single `=` filter. That's backwards from what the SQL looks like on the page, and it only makes sense if `factory_code` isn't a useful filter here - either it's not indexed on this view, or it's not selective enough to prune much, and the view ends up materializing most of the underlying join regardless of what's in the `WHERE` clause. I haven't run `EXPLAIN` against the live view to confirm which; that's the open item this post can't close.

## The query with no filter at all

One more shape, a single execution, tied for the single worst execution time in the whole log at 6.7 seconds:

```sql
select * from doc_revisions_backup limit ?, ?;
```

No `WHERE` clause. A paginated scan of a backup table using `LIMIT offset, count`. `OFFSET`-based pagination has a cost that grows with the offset itself, independent of any filter - MySQL still has to read and discard every row up to the offset before it can return anything, so a deep page against a table nobody bothered to index or prune (because it's a backup, so why would it need one) gets slow exactly where you'd stop looking for a performance problem. Someone - or some admin tool - is paging through an unfiltered backup copy the same way the app pages through live data, and the backup table inherited none of the indexing the live tables have.

## What this changes about how I'd read this log next time

Sorting a slow query log by max execution time or by how intimidating the SQL looks both miss the same thing: neither tells you where the aggregate cost sits. The `IN`-clause query lost on both counts - looked the worst, cost the least. The two shapes actually worth fixing were a repeated unindexed filter that never once looked dangerous on its own, and a filter-less scan that only stood out because nothing was bounding how deep its pagination could go.

## What I haven't verified

- No `EXPLAIN` output on `doc_latest_revisions` or `training_assignments` yet - I'm inferring "missing or ineffective index" from timing, not from a query plan.
- The COUNT/SELECT pairing is an inference from aggregated first/last timestamps per shape, not from correlating individual executions by connection ID. It held up for the two pairs I checked closely; I haven't confirmed it for the other three.
- Whether `doc_revisions_backup` is reachable from the same endpoint as the live listing screen, or is a separate admin path - that changes whether the fix is "add an index" or "stop exposing this table to unbounded pagination at all."

## Takeaways

- Read a slow query log top to bottom before sorting it. The query that looks worst on the page and the query that costs the most aggregate time are frequently not the same row.
- A COUNT and a SELECT sharing one filter is two scans for one user action. If your UI needs both a total and a page of results, it's worth checking whether your database can give you both in one pass (a window function, or a result you cache between the two calls) before you accept doubling every listing query.
- `LIMIT offset, count` gets more expensive as the offset grows, filter or no filter. A backup table that was fine to leave unindexed becomes a liability the moment something starts paging deep into it.
- A long, ugly `IN` clause is easy to blame on sight. Time it before you rewrite it.
