---
title: "Spreadsheet-to-PDF Troubleshooting - A 'Fit to One Page Wide' Fix That Shrank a Cover Page to a Postage Stamp"
date: 2026-12-23
draft: false
tags: ["gcexcel", "pdf-generation", "page-layout", "nodejs", "java-bridge"]
categories: ["Backend"]
description: "A page-setup flag meant to stop a cover page from spilling onto a second sheet passed every local test, then came back from the real conversion server shrunk to roughly a tenth of its size."
showToc: true
---

A generated PDF cover page was spilling onto a second page: the rightmost column of a table was getting cut off and printed alone on page two. The obvious fix was to tell the spreadsheet engine to fit the sheet to one page wide. It looked safe, it passed the unit tests, and it still made the output unusable the moment it reached the real conversion server.

## Diagnosing the overflow

My first assumption was that the cover was too tall. Rendering both pages as images showed otherwise: every row fit, but page one was cut off at the right edge, and page two held only that one strip. The cover was too wide, not too tall.

The sheet's column widths summed to about 680px, and the printable width of an A4 page with narrow margins is about 770px. On paper it should have fit with room to spare. The sheet had no fit-to-page setting at all, so nothing would shrink it if the server doing the conversion ended up drawing those columns wider than the layout assumed. My working theory was a missing font: if the server lacked the template's font and measured column widths using a wider fallback, 680px of "designed" width could easily render past 770px. I never confirmed that theory, and a later render cast real doubt on it.

## The fix, and why it shipped too early

The spreadsheet library ([GcExcel](https://www.grapecity.com/documents-api-excel-net)) exposes page setup directly, so the change was small: after the existing cell-shrinking step, turn off percent-based zoom and tell the sheet to fit one page wide by zero pages tall, where zero is documented to mean "no limit."

```js
// After
function fitSheetsToPageWidth(workbook) {
  for (const sheet of workbook.getWorksheets()) {
    const setup = sheet.getPageSetup();
    setup.setZoom(false);
    setup.setFitPagesWide(1);
    setup.setFitPagesTall(0); // 0 = no limit, so long revision-history tables still paginate
  }
}
```

I wrote a scratch script to confirm the library actually writes `tall = 0` into the saved file the way I assumed. It hung inside the Java bridge the library uses under the hood and never produced output after fifteen minutes. So I had exactly one piece of evidence - a passing local test - and zero evidence about what the real renderer would do with the saved file. I pushed to the development branch anyway, and when asked to promote the change, to the test branch as well.

## What the real server did

The next conversion came back with the cover correctly on one page - and drawn at roughly a tenth of its real size, crammed into the top-left corner. Revision-history pages, which go through the identical code path, rendered fine.

That result rules out my `tall = 0` worry about long tables, because those tables were unaffected. It points squarely at the cover sheet itself: the server fit something roughly ten times wider than the visible content onto the page. Either the saved file declared a used range far larger than what the cover actually occupies, or the server mishandles "fit one page wide, unlimited tall" on a sheet shaped like this one. Without the actual generated file from that server, I couldn't tell which, and the hung Java-bridge script meant I never got to look.

I reverted with a new revert commit on both branches - fast-forward only, no history rewrite - and the resulting code matched the pre-change version exactly. Tests passed, because of course they did; the local test only ever verified that the setting could be applied, never what it did on the server that mattered.

## A side finding that broke my theory

A later, unrelated render showed the cover on one page with every column visible, and the rendered table width matched the original 680px figure exactly - meaning the server had *not* drawn the columns wider that time. That contradicts the missing-font theory directly. The only visible difference between the two renders was one fewer row in an approval table elsewhere on the sheet. The original overflow still has no confirmed cause.

That same render exposed a second, smaller bug: unequal left and right margins on the cover, because the template never sets horizontal centering and GcExcel places an uncentered sheet flush against the left margin by default. That one has an obvious fix (`setup.setCenterHorizontally(true)`, or set it in the template) - I just haven't shipped it yet, on the theory that a quiet branch is a bad place to stack a second unverified layout change on top of the first.

## Takeaways

- A passing local test on a page-layout setting only proves the setting can be applied, not that the renderer honors it the way you expect. Page layout is rendering behavior, not library behavior - verify it against the actual server before it leaves development.
- "Zero means unlimited" is a documented convention, not something you can see. If you can't inspect what the library actually wrote into the file, treat the behavior as unknown rather than assumed.
- When a verification script hangs, that's a result, not a delay. Report the claim as unverified and stop - don't let a deadline push an unverified change into the next environment.
- A root cause that explains one failure can get contradicted by the next data point. The font theory looked reasonable until a later render ruled it out; I still don't have the real cause, and I'd rather say that than make one up.
- Revert cleanly and fast-forward only. Getting back to a known-good state shouldn't need its own investigation later.
