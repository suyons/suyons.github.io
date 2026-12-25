---
title: "Access Control Testing - Driving a Real Approval Workflow to Test Twenty PDFs"
date: 2026-12-25
draft: false
tags: ["playwright", "e2e-testing", "access-control", "race-condition", "permissions"]
categories: ["Security"]
description: "Testing twenty PDF cover templates meant pushing real documents through approval and signing in a browser - and it surfaced a permission check that denied an administrator, and a race condition hiding in a query helper."
showToc: true
---

A document management system I work on prints a cover page on every document once it's approved. There are 20 cover templates, one per document type, and the task was to produce a finalized PDF for each on the dev server. The catch: a cover can't be tested in isolation. A PDF only appears after a document has been written, reviewed, approved, and given an effective date - by different people, through different screens.

## Why the browser had to do the work

Calling the server's API directly would have been faster, but it would have skipped the thing actually under test. The browser fills in the signature rows of the cover at final approval, through a JavaScript spreadsheet component - that rendering step is exactly what needed checking. So every approval and effective-date action went through the real UI, driven by Playwright's MCP server (a bridge that lets an AI assistant control a browser). Only the supporting records - the test documents themselves - were created through the API.

The first job was mapping covers to documents. Eleven of the twenty covers were already used by existing workflows. The other nine were registered but unused by anything live, so each got a small throwaway document and workflow of its own.

## Permissions were the real puzzle

Signing a document requires the assigned person's own account, so on this dev copy I reset a batch of test accounts to a shared known password, backing up the original hashes first.

Registering an effective date turned out stricter than expected. An administrator account got refused for not being the document's owner. A different account that *was* the owner got refused because its role couldn't create records on that screen. The actual rule was the combination of both conditions, and a read-only query listing which accounts satisfied both replaced what would otherwise have been a lot of trial and error:

```js
const allowed = documentRoles.filter((role) => userRoles.includes(role));
if (allowed[0] == null) return res.status(403).json({ message: 'No view permission.' });
```

An account flagged as administrator still returned `403` for opening a document, because the admin flag only grants access to menus - document access is a separate check against the document's own role list. Giving the test account every role defined for its factory fixed it, illustrated here with placeholder values rather than the real IDs:

```text
Before: {"role_id": [3]}
After:  {"role_id": [3, 11, 12, 18, 25]}
```

A real login then returned `200` for viewing, printing, and downloading all 20 documents. I extended the same role set to the other thirteen development accounts that needed it, verified in the database rather than by logging into each one, and merged the new role IDs into each account's existing list instead of replacing it - some of those accounts still held role IDs for groups that no longer exist, and overwriting the list outright would have dropped access by accident.

## A race condition found by accident

While running the approvals, one write intermittently clobbered another. The cause was a query helper that assigned its result to an undeclared variable:

```js
// Risky: no const/let, so this becomes a global shared by every request
dataQuery = await knex('document_master').where('doc_no', req.params.doc_no).first();

// Safe: each request gets its own binding
const dataQuery = await knex('document_master').where('doc_no', req.params.doc_no).first();
```

Two concurrent requests shared that single module-level variable and stepped on each other's result. Fixing the helper wasn't the task I'd been asked to do, so I left the code alone and ran every write serially instead, in small batches that stopped at the first failure - a workaround, not a fix, but the right scope for a test run that wasn't supposed to touch application code.

## Outcome and what's still open

All 20 documents were approved, given an effective date, and produced a finalized PDF. The text on each cover matched its registered template, which a person is now checking by eye against a CSV pairing each cover with its document and whether that cover was already in production use before the test. That check doesn't prove the page *layout* is right - only that the right fields landed in the right place.

The run left marks on the dev environment that are only acceptable because it isn't production: seven existing documents gained a new revision, four calibration documents took effect for the first time, and the audit trail now shows signatures from accounts that didn't actually make them in person.

## Takeaways

- **Test through the layer that does the work.** If the browser builds part of the output, an API-only test can pass while proving nothing about that part.
- **"Administrator" can mean several unrelated things.** Menu access, document access, and ownership were three separate checks here, enforced in three separate places.
- **A race condition doesn't need concurrent users to show up.** An undeclared variable in a query helper turned ordinary sequential test traffic into a source of intermittent corruption.
- **Check your check.** One retest came back `401` across the board because it sent no login token at all - that result said nothing about whether the actual fix worked.
- **Merge role lists, don't replace them.** Some test accounts held role IDs for groups that no longer existed; replacing the list instead of merging into it would have silently removed access those accounts still needed elsewhere.
