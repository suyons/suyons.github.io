---
title: "Database Migration - An Export Tool Rejected a View SQL Server Ran Just Fine"
date: 2026-12-25
draft: false
tags: ["sql-server", "sqlpackage", "openjson", "database-migration", "foreign-keys"]
categories: ["Databases"]
description: "A bacpac export failed on a view that queried fine on both servers. The real bug was in the export tool's schema validator, and the fix meant switching formats, then checking what a clean import message doesn't mention."
showToc: true
---

I needed a full copy of a production SQL Server database in dev. In Oracle this is a routine `expdp`/`impdp` job; SQL Server has no single equivalent, and on a server where a native `BACKUP` would have landed on a disk I couldn't reach, the realistic options narrowed to Microsoft's `sqlpackage` command-line tool.

## Two formats, one validator

`sqlpackage` has two file formats that carry both schema and data:

- A `.bacpac`, made with `Export` and loaded with `Import`. It validates the schema strictly before writing anything.
- A `.dacpac` with table data included, made with `Extract` and loaded with `Publish`. Its validation can be turned off.

A `.bacpac` is the usual choice for moving a whole database, so that's where I started. It failed after about 14 seconds, before exporting a single row:

```text
Error SQL71501: View [dbo].[document_process] has an unresolved reference
to object [dbo].[document_revision].[work].
```

## The view wasn't broken

The message reads like a view pointing at a column that doesn't exist, and that was my first guess too. It was wrong - the view ran fine on both servers. Simplified and renamed here, it unpacks JSON in two passes:

```sql
SELECT step.*
FROM document_revision r
CROSS APPLY OPENJSON(r.details, '$.approval.request') WITH (
    WORK nvarchar(max) '$.work' AS JSON
) AS process_data
CROSS APPLY OPENJSON(process_data.work) WITH (
    ACTION_NAME varchar(50) '$.work_name'
) AS step;
```

`work` isn't a column of `document_revision` - it's produced by the first `OPENJSON` call and consumed by the second. SQL Server resolves that correctly at query time. `sqlpackage`'s static schema validator doesn't trace values through `OPENJSON`; it sees a reference to `document_revision.work`, finds no such column, and reports the view as broken. Rewriting a working production view to satisfy an export tool's blind spot wasn't on the table, so I switched formats instead:

```powershell
# Before: strict validation, fails on the view
sqlpackage /Action:Export /SourceConnectionString:$source /TargetFile:prod.bacpac

# After: schema plus all table data, validation skipped
sqlpackage /Action:Extract /SourceConnectionString:$source /TargetFile:prod.dacpac `
  /p:ExtractAllTableData=True /p:VerifyExtraction=False
```

The extract took under three minutes and produced a 635 MB file. Skipping validation meant a successful export proved nothing on its own - the real test had to be the load.

## Load beside, compare, then swap

Rather than overwrite the dev database directly, I took a checksummed backup of it, verified the backup, and loaded production into a new database next to it - logins, users, and permissions excluded. The load took about eight and a half minutes.

Then I compared catalog metadata between production and the copy: objects, columns, indexes, foreign keys, view and procedure definitions, row counts. That comparison caught something `sqlpackage`'s success message never mentioned - one foreign key had been left disabled, and four others were enabled but not trusted. Each got the same fix, worded oddly but correct:

```sql
ALTER TABLE dbo.document_revision
  WITH CHECK CHECK CONSTRAINT fk_document_revision_workflow;
```

The first `CHECK` validates existing rows against the constraint; the second re-enables it. With all five passing, I stopped the dev application and swapped the databases with two renames:

```sql
ALTER DATABASE [AppDb]     MODIFY NAME = [AppDb_OLD];
ALTER DATABASE [AppDb_NEW] MODIFY NAME = [AppDb];
```

A failed import at this point couldn't have touched the database already in use, and rolling the swap back would have been the same two renames in reverse.

## What's confirmed and what isn't

Dev now runs on a copy of production. Row counts differ by 27 out of 42.2 million, concentrated in history, login, and notice tables that production was likely still writing to during the extract - an unvalidated `.dacpac` extract isn't a transactionally consistent snapshot, so some drift against a busy source is expected. The application restarted, answered requests, and connected to the new database cleanly. What I checked was row counts and catalog metadata, not the contents of every row, and I haven't logged in and clicked through the screens yet. Production logins, users, and permissions were deliberately left out of the copy, and the application's file storage wasn't touched, so some rows in dev will point at document files dev doesn't actually have on disk.

## Takeaways

- **Test the object before blaming it.** A validator error is a claim made by a tool, not a fact about the database. One query against both servers showed the view was fine - the tool's static analysis just couldn't follow a value through `OPENJSON`.
- **"Successfully published" isn't verification.** Check for disabled and untrusted foreign keys after a load, and diff the metadata against the source. A clean exit code doesn't mean a clean result.
- **Load beside, then rename.** A failed import can't damage the database still in use, and rolling back is a pair of renames, not a restore.
- **An unvalidated extract isn't a consistent snapshot.** If the source is still taking writes during the extract, expect small row-count drift, or extract from a restored backup instead.
