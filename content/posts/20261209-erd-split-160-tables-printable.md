---
title: "Database Design - Splitting a 160-Table ERD So It's Still Readable on Paper"
date: 2026-12-09
draft: false
tags: ["erd", "database-design", "documentation", "draw-io"]
categories: ["Databases"]
description: "Auto-generating entity-relationship diagrams from a 160-table production schema was the easy part. Getting the result to print at a legible size took three rounds of splitting, and the boundary that worked wasn't the one I started with."
showToc: true
---

A database design document needed entity-relationship diagrams generated straight from a live schema - 160 tables, read-only queries only, no write access to risk. Producing boxes and lines from the schema metadata was the easy part. Getting a human to read the result on an A4 printout took three attempts.

## Attempt 1: one diagram

Every table, every relationship, one canvas. It rendered. It was also shaped like a banner - many times taller than it was wide, because an automatic layout has to place 160 boxes somewhere, and "somewhere" ends up being a long thin strip once you add enough of them. Nobody was going to scroll through that to find a foreign key.

## Attempt 2: one diagram per chapter

The schema already had a natural grouping - the design document's own chapter structure, each chapter covering one business area. Splitting along it cut the page count down fast, but the largest chapters still held 30 to 44 tables each. At that density, printed on A4, table names and column lists come out around 2 to 3 point text. Readable on a laptop at 400% zoom. Not readable on paper.

## Attempt 3: split again, and keep the cross-references visible

The fix was to split the large chapters a second time, along a finer boundary - business sub-area within the chapter - until no single diagram held more than 10 tables. That produced 30 diagrams instead of the original handful.

The risk with splitting this far is losing the relationships that cross a boundary: table X in diagram 3 has a foreign key into table Y in diagram 11, and if diagram 3 only draws the tables it "owns," that edge just disappears. The fix was to draw the referenced table anyway, wherever it's referenced from - as a grey, name-only box with no column list - so the relationship line still has somewhere to land. The reader loses the column detail for that one box, not the fact that the relationship exists.

Even at 10 tables per diagram, columns alone didn't guarantee a readable page - relationship lines kept cutting straight through table bodies, because the layout was free to place boxes anywhere and route lines through whatever sat in between. Lining tables up in aligned columns and routing every line through the gaps between columns, instead of across them, fixed that: lines travel through empty space, table bodies stay unobstructed.

## What's left to live with

Printed column text now runs about 4.6 to 8 point across the 30 diagrams - readable with a careful eye, not at a glance. The remaining compromise is that when two or three relationship lines share the same gap between columns, they run parallel and merge visually. Tracing one specific relationship among several is easier in the editable source, where you can click a line, than on the printed page.

## Takeaways

- An automatic layout has no opinion on what a human reader considers one unit to look at. Splitting along boundaries the reader already uses - chapters, business sub-areas - beats splitting purely by table count.
- Decide a target like "printed font size" before generating anything. The first version only failed that target after it was printed, which meant redoing the split instead of picking the limit up front.
- Don't drop a table just because it isn't "this diagram's." A grey, column-free placeholder box keeps a cross-boundary relationship visible without pretending every diagram is self-contained.
- Aligning nodes into a grid and routing connectors through the gaps is a general fix for lines running through boxes in any auto-layout tool, not specific to one.
