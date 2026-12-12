---
title: "Database Design - Deleting a Tenant Means Deleting Twice, in a Specific Order"
date: 2026-12-11
draft: false
tags: ["postgres", "multi-tenant", "database-design", "file-storage"]
categories: ["Databases"]
description: "Deleting a tenant cascades cleanly through Postgres. It can't cascade into the file system in the same transaction, so the order you do the two deletes in decides what a crash leaves behind."
showToc: true
---

A tenant on a multi-tenant flight-data platform I'm designing isn't just rows. Each tenant also owns raw flight files sitting on disk, outside the database entirely. Deleting a tenant has to remove both, and the two don't share a transaction - Postgres can cascade its own foreign keys in one commit, but there's no equivalent that reaches out and deletes files as part of that commit. Whatever triggers the file deletion runs as a separate step, which means it can fail, or the process can die, between the two.

## Pick the order whose failure is cheap

Given two deletes that can't be atomic together, the question is which one goes first - and the answer comes from asking what a half-finished delete leaves behind in each order.

Delete the files first, then the rows: if the process dies after the files are gone but before the rows are, you're left with database rows pointing at flight files that no longer exist. Anything that reads those rows - the playback UI, an export job - now has to handle "the row says this flight exists, the file doesn't," which is a failure mode every reader has to defend against.

Delete the rows first, then the files: if the process dies after the rows are gone but before the files are, you're left with orphaned files nobody points to anymore. That costs disk space. Nothing reads them, because nothing can reach them without the rows that are already gone.

Wasted disk is a cheaper problem than a dangling reference, so rows go first.

## A folder per tenant turns N deletes into one

The files themselves got restructured at the same time, which is what makes "delete the files" a single operation instead of an enumerate-and-delete loop:

```text
Before   storage/flight_raw/<flight_id>.txt
After    storage/flight_raw/<tenant_id>/<flight_id>.txt
```

Once every tenant's files live under one directory, deleting a tenant's files is one recursive folder delete instead of a loop that has to look up every flight ID that belonged to that tenant and remove each file individually - fewer syscalls, and no way to half-finish and leave some files behind while believing you got them all.

## A sweep catches what the ordering doesn't

Rows-before-files fixes what a *partial* failure leaves behind, but it doesn't fix the case where the process dies right after deleting the rows and never gets to the file delete at all - that leaves a complete, if orphaned, tenant folder sitting on disk indefinitely. A cleanup pass at server startup compares the folders under `storage/flight_sortie_raw/` against the tenants that still exist in the database, and removes any folder whose tenant doesn't. The ordering decides what a crash leaves behind; the sweep decides it doesn't stay there forever.

## The folder name is also a stored identifier

Making the tenant ID double as a folder name means it inherits filesystem constraints it didn't have before. The platform settled on restricting `tenant_number` to `^[a-z][a-z0-9_]{0,31}$` - lowercase letters, digits, and underscores, starting with a letter. The lowercase-only part matters more than it looks: several common filesystems (and file shares) treat names as case-insensitive, so two tenants named `Acme` and `acme` would resolve to the same directory on one of those and to two different ones on a case-sensitive system. Forcing lowercase at the database layer means the directory name can never collide with another tenant's, on any filesystem the data happens to land on.

The platform also added a confirmation step where deleting a tenant requires typing the tenant's name back, rather than a single confirm click - a reasonable match for an operation that cascades through every table and every file the tenant owns, and that the startup sweep will finish even if the request that triggered it doesn't survive.

## Outcome

This is a design and schema change, not yet exercised against production data - the folder restructuring and the startup sweep are both still work to implement. The ordering argument doesn't need runtime testing to hold, though: it's a property of what each half-finished state means, not of how the code happens to be written.

## Takeaways

- When two deletes across two systems can't share a transaction, don't pick the order at random - work out what each system's partial failure leaves behind, and delete the side whose dangling reference is dangerous *before* the side that's merely wasted space.
- A folder-per-tenant (or per-owner) layout turns a bulk delete into one directory removal instead of an enumerate-and-delete loop, and removes the chance of enumerating incompletely.
- An ordering rule bounds what a *partial* failure leaves behind; it doesn't make the leftover disappear. Pair it with a periodic sweep that reconciles the file system against the database for whatever a full failure skipped entirely.
- If an identifier is going to double as a file or folder name, constrain it for the filesystem's rules (case sensitivity, length, allowed characters) at the point it's created, not after the first collision.
