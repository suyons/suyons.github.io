---
title: "Document Editor Security - Hiding the Print Button Isn't Access Control"
date: 2026-12-01
draft: false
tags: ["onlyoffice", "document-editor", "access-control", "pdf", "qpdf"]
categories: ["Security"]
description: "A client wanted print preview without print access in an embedded ONLYOFFICE editor. One permission flag turned out to gate the whole flow - Ctrl+P, the menu entry, and the preview itself - and hiding a button in a cross-origin iframe wasn't a fix, just a cosmetic one."
showToc: true
---

A client of a document management system asked for something that sounded simple: let me preview how my spreadsheet will print, but don't let me actually print it. Print was already blocked on purpose - these are controlled documents, and printing a controlled document outside the approved workflow isn't allowed. The ask was to split preview out of that block.

## One permission, one flow

The system embeds the ONLYOFFICE editor and turns printing off like this:

```js
permissions: { print: false }
```

I went looking for a separate "preview only" permission and didn't find one. Flip `print` to `true` and you get the whole flow back at once: Ctrl+P, the File menu entry, the print dialog's own preview pane, and the Print button. I didn't find a documented way to keep the preview and lose just the button, though I didn't read the full event reference closely enough to call that settled.

## Why hiding it from the outside doesn't work

The obvious shortcut - hide the print button with CSS, or intercept the click - doesn't survive contact with how the editor is deployed. It runs in a cross-origin iframe, so the host page's styles and scripts can't reach inside it at all. Patching the editor's own web files on the self-hosted server was the other option on paper, and the other reason not to: the next vendor update overwrites whatever you changed.

Even setting that aside, hiding the button wouldn't have bought anything real. The moment `print: true` is set, the full printable document is already sitting in the browser. A hidden button is restorable with the browser's own developer tools in about ten seconds. Access control that lives entirely in which DOM element is visible isn't access control - it's a suggestion.

## Two alternatives that actually keep printing off

Since the permission can't be split, the fix is to offer a different view that never asks for the permission at all.

- **Page Break Preview** (View tab, ONLYOFFICE Docs 7.4 and later) shows the sheet split into the pages it would print as, in one click, with `print` still set to `false`. It's not a pixel-exact preview - I expect it skips headers and footers, the way Excel's equivalent view does, but I haven't verified that against a real file yet.
- **A print-locked PDF.** The system already had a PDF export path, so the other option is exporting to PDF and then running `qpdf` against it to deny printing, modification, and content extraction. This only holds if the viewer actually respects those flags - in pdf.js, for instance, that means the `enablePermissions` option has to be turned on, which isn't the default. There are also user reports of spreadsheet-to-PDF conversion dropping headers and footers on export, so this route needs a test with a real document before anyone trusts it for a controlled form.

## Outcome and what's still open

No code shipped out of this - it was an investigation into whether preview-without-print was even possible, and the answer is: not by splitting the permission, only by picking a different view. Still unverified: which ONLYOFFICE server version is actually deployed, whether the viewer-mode View tab exposes Page Break Preview the same way the editor does, and whether either alternative renders headers and footers correctly on a real controlled form.

## Takeaways

- When a vendor puts two behaviors behind one switch, don't try to peel them apart with UI tricks. Look for a different feature that was never wired to that switch in the first place.
- A cross-origin iframe is a hard boundary against your own host page's CSS and JavaScript - which cuts both ways. It also means the client can't quietly rewrite the editor's behavior.
- Hiding a control from the user is not the same as revoking the capability. If the data is already client-side and printable, a hidden button is cosmetic.
